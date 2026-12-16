---
name: kubeblocks
description: Generate and validate KubeBlocks PostgreSQL, Redis, and S3/MinIO cluster manifests using this repository's Spinnaker parameter, storage, Service, NodePort, and Ingress conventions.
---

# KubeBlocks Manifest Skill

Use this skill when creating or modifying KubeBlocks-backed Kubernetes resources in this repository.

## Repository Conventions

- Use `apps.kubeblocks.io/v1` with `kind: Cluster`.
- Put the cluster in `${parameters.namespace}`.
- Use `${parameters['appname']}` for application-scoped names.
- Add fixed component suffixes such as `-db`, `-redis`, or `-s3`.
- Use `terminationPolicy: DoNotTerminate` for data-bearing clusters.
- Use `truenas-nfs` only for storage that is backed by the cluster's NFS provisioner.
- Add a dedicated NodePort or ClusterIP Service for database clients that need to reach the KubeBlocks pods.
- Add an NGINX Ingress for HTTP-based S3/MinIO endpoints.
- Keep resource names, image names, ports, storage classes, and hosts explicit unless the repository already uses a parameter for them.

## PostgreSQL

For PostgreSQL database initialization Jobs, use `postgres:18-alpine`, `restartPolicy: OnFailure`, and idempotent `psql` statements with `\gexec`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ${parameters['appname']}-postgres-init
  namespace: ${parameters.namespace}
  annotations:
    strategy.spinnaker.io/recreate: "true"
spec:
  backoffLimit: 10
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: init
          image: postgres:18-alpine
          env:
            - name: PGHOST
              value: ${parameters['appname']}-db
            - name: PGDATABASE
              value: postgres
            - name: PGUSER
              valueFrom:
                secretKeyRef:
                  name: ${parameters['appname']}-db-postgresql-account-postgres
                  key: username
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: ${parameters['appname']}-db-postgresql-account-postgres
                  key: password
          command: ["/bin/sh", "-c"]
          args:
            - |
              set -eu
              until pg_isready -h "$PGHOST" -U "$PGUSER" -d "$PGDATABASE" -t 5; do sleep 5; done
              psql <<'SQL'
              SELECT 'CREATE DATABASE spotme_dev'
              WHERE NOT EXISTS (SELECT FROM pg_database WHERE datname = 'spotme_dev')
              \gexec
              SQL
```

Use the PostgreSQL cluster and primary-only NodePort pattern below.

```yaml
apiVersion: apps.kubeblocks.io/v1
kind: Cluster
metadata:
  name: ${parameters['appname']}-db
  namespace: ${parameters.namespace}
spec:
  clusterDef: postgresql
  topology: replication
  terminationPolicy: DoNotTerminate
  componentSpecs:
    - name: postgresql
      componentDef: postgresql
      replicas: 1
      resources:
        requests:
          cpu: "100m"
          memory: "512Mi"
        limits:
          cpu: "500m"
          memory: "1Gi"
      volumeClaimTemplates:
        - name: data
          spec:
            storageClassName: truenas-nfs
            accessModes:
              - ReadWriteOnce
            resources:
              requests:
                storage: "5Gi"
```

For a PostgreSQL NodePort, select the primary pod explicitly:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ${parameters['appname']}-db
  namespace: ${parameters.namespace}
spec:
  type: NodePort
  selector:
    app.kubernetes.io/instance: ${parameters['appname']}-db
    apps.kubeblocks.io/component-name: postgresql
    kubeblocks.io/role: primary
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
      nodePort: 31447
```

Rules:

- The Service name and `app.kubernetes.io/instance` must match the cluster name.
- Never select all PostgreSQL replicas. Only the primary should receive writes.
- Specify `nodePort` only when a stable externally configured port is required.
- If `nodePort` is omitted, Kubernetes allocates an available port.
- Store database credentials in the KubeBlocks-generated account Secret, not in the manifest.
- Common generated Secret names are `${parameters['appname']}-db-postgresql-account-postgres`.
- Typical Secret keys are `username` and `password`.

Example Secret consumption:

```yaml
env:
  - name: DB_USERNAME
    valueFrom:
      secretKeyRef:
        name: ${parameters['appname']}-db-postgresql-account-postgres
        key: username
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: ${parameters['appname']}-db-postgresql-account-postgres
        key: password
```

## Redis

Use a standalone Redis cluster for a single replica.

```yaml
apiVersion: apps.kubeblocks.io/v1
kind: Cluster
metadata:
  name: ${parameters['appname']}-redis
  namespace: ${parameters.namespace}
spec:
  clusterDef: redis
  topology: standalone
  terminationPolicy: DoNotTerminate
  componentSpecs:
    - name: redis
      replicas: 1
      resources:
        requests:
          cpu: "25m"
          memory: "128Mi"
        limits:
          cpu: "100m"
          memory: "256Mi"
      volumeClaimTemplates:
        - name: data
          spec:
            storageClassName: truenas-nfs
            accessModes:
              - ReadWriteOnce
            resources:
              requests:
                storage: "1Gi"
```

Redis NodePort Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ${parameters['appname']}-redis
  namespace: ${parameters.namespace}
spec:
  type: NodePort
  selector:
    app.kubernetes.io/instance: ${parameters['appname']}-redis
    apps.kubeblocks.io/component-name: redis
  ports:
    - name: redis
      port: 6379
      targetPort: 6379
```

Rules:

- Redis authentication may be exposed through a generated account Secret.
- Common generated Secret names are `${parameters['appname']}-redis-redis-account-default`.
- Typical Secret keys are `username` and `password`.
- Add `nodePort` only when external access is intentionally required.

## S3/MinIO

For Kubernetes Jobs that initialize MinIO buckets or interact with S3-compatible storage, use:

```yaml
image: public.ecr.aws/aws-cli/aws-cli:latest
```

Prefer `aws s3` or `aws s3api` commands with an explicit `--endpoint-url` for MinIO Jobs.

For MinIO bucket initialization Jobs, use path-style S3 addressing:

```yaml
command: ["/bin/sh", "-c"]
args:
  - |
    set -eu
    cat > /tmp/aws-config <<'AWS_CONFIG'
    [default]
    s3 =
        addressing_style = path
    AWS_CONFIG
    export AWS_CONFIG_FILE=/tmp/aws-config

    endpoint=http://${parameters['appname']}-s3:9000
    until aws --endpoint-url "$endpoint" s3api list-buckets >/dev/null 2>&1; do
      sleep 5
    done
```

Use `restartPolicy: OnFailure` and reference the generated account Secret. The account Secret name and key names vary by KubeBlocks add-on version; verify the generated Secret in the target cluster.

When a Job is installed in the same reconciliation as the KubeBlocks cluster, do not use a mandatory `secretKeyRef`. That blocks pod startup until the add-on creates the Secret. Mount the generated Secret as an optional projected volume and wait for the credential files inside the container:

```yaml
volumeMounts:
  - name: minio-root-secret
    mountPath: /var/run/secrets/minio
    readOnly: true
volumes:
  - name: minio-root-secret
    secret:
      secretName: ${parameters['appname']}-s3-minio-account-root
      optional: true
```

Then wait for `username` and `password` files before starting AWS CLI operations.

Complete bucket initialization Jobs should use this structure:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ${parameters['appname']}-s3-init-dev
  namespace: ${parameters.namespace}
  annotations:
    strategy.spinnaker.io/recreate: "true"
spec:
  backoffLimit: 10
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: init
          image: public.ecr.aws/aws-cli/aws-cli:latest
          env:
            - name: AWS_ACCESS_KEY_ID
              valueFrom:
                secretKeyRef:
                  name: ${parameters['appname']}-s3-minio-account-root
                  key: username
            - name: AWS_SECRET_ACCESS_KEY
              valueFrom:
                secretKeyRef:
                  name: ${parameters['appname']}-s3-minio-account-root
                  key: password
            - name: AWS_DEFAULT_REGION
              value: us-east-1
          command: ["/bin/sh", "-c"]
          args:
            - |
              set -eu
              cat > /tmp/aws-config <<'AWS_CONFIG'
              [default]
              s3 =
                  addressing_style = path
              AWS_CONFIG
              export AWS_CONFIG_FILE=/tmp/aws-config

              endpoint=http://${parameters['appname']}-s3:9000
              bucket=spotme-dev

              until aws --endpoint-url "$endpoint" s3api list-buckets >/dev/null 2>&1; do
                sleep 5
              done

              aws --endpoint-url "$endpoint" s3api head-bucket --bucket "$bucket" 2>/dev/null || \
                aws --endpoint-url "$endpoint" s3api create-bucket --bucket "$bucket"
```

Use a two-replica MinIO cluster. The current `minio-1.0.2` ComponentDefinition rejects fewer than 2 replicas with `replicas 1 out-of-limit [2, 32]`.

```yaml
apiVersion: apps.kubeblocks.io/v1
kind: Cluster
metadata:
  name: mts-s3
  namespace: ${parameters.namespace}
spec:
  terminationPolicy: DoNotTerminate
  componentSpecs:
    - name: minio
      componentDef: minio
      replicas: 2
      resources:
        requests:
          cpu: "100m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
      volumeClaimTemplates:
        - name: data
          spec:
            storageClassName: truenas-nfs
            accessModes:
              - ReadWriteOnce
            resources:
              requests:
                storage: "15Gi"
```

S3 API NodePort Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mts-s3-minio-nodeport
  namespace: ${parameters.namespace}
spec:
  type: NodePort
  selector:
    app.kubernetes.io/instance: mts-s3
    apps.kubeblocks.io/component-name: minio
  ports:
    - name: s3-api
      port: 9000
      targetPort: 9000
```

S3 API Ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mts-s3
  namespace: ${parameters.namespace}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
spec:
  ingressClassName: public
  rules:
    - host: mts-s3.mts-lab.net
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: mts-s3-minio
                port:
                  number: 9000
```

The KubeBlocks-generated MinIO Service is normally the internal backend for the Ingress. The NodePort Service is for direct network access.

MinIO console ingress pattern:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mts-s3-console
  namespace: ${parameters.namespace}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
spec:
  ingressClassName: public
  rules:
    - host: mts-s3-console.mts-lab.net
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: mts-s3-minio
                port:
                  number: 9001
```

## ClusterIP Service

Use ClusterIP when only workloads inside the Kubernetes cluster need access.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ${parameters['appname']}-db
  namespace: ${parameters.namespace}
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/instance: ${parameters['appname']}-db
    apps.kubeblocks.io/component-name: postgresql
    kubeblocks.io/role: primary
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

## NodePort Service

Use NodePort for direct external access to a database or Redis endpoint.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ${parameters['appname']}-db
  namespace: ${parameters.namespace}
spec:
  type: NodePort
  selector:
    app.kubernetes.io/instance: ${parameters['appname']}-db
    apps.kubeblocks.io/component-name: postgresql
    kubeblocks.io/role: primary
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

NodePort considerations:

- Kubernetes will allocate a NodePort when `nodePort` is omitted.
- The range must be allowed by the cluster configuration.
- A NodePort is cluster-wide; do not assume a fixed port is unique or available.
- Use `kubeblocks.io/role: primary` for PostgreSQL write traffic.
- Do not expose Redis or PostgreSQL through NodePort unless external access is required and network controls exist.

## Ingress

Use this pattern for HTTP and WebSocket-compatible applications.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ${parameters['appname']}
  namespace: ${parameters.namespace}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
spec:
  ingressClassName: public
  rules:
    - host: ${parameters.host}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ${parameters['appname']}
                port:
                  number: 8080
```

Ingress rules:

- `pathType: Prefix` is suitable for application roots.
- The backend Service must exist in the same namespace.
- The Service port is the logical Service port, not a container port or NodePort.
- Use `public` as the ingress class only when it matches the target cluster.
- DNS must point the `host` value to the ingress load balancer.

## Kustomization

For a standalone database package:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: ${parameters.namespace}

resources:
  - postgres.yml
  - service.yml
  - postgres-init-job.yml
```

For S3/MinIO:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: ${parameters.namespace}

resources:
  - minio.yml
  - ingress.yml
  - ingress-console.yml
  - service-nodeport.yml
```

## Parameter Guidance

Use these parameters consistently:

- `parameters.namespace`: workload namespace.
- `parameters['appname']`: base application or cluster name.
- `parameters.host`: complete Ingress hostname.

Fixed names and values may remain in component manifests when they are not deploy-variant configuration.

Examples:

- PostgreSQL: `${parameters['appname']}-db`
- Redis: `${parameters['appname']}-redis`
- S3/MinIO: `${parameters['appname']}-s3`
- PostgreSQL port: `5432`
- Redis port: `6379`
- MinIO S3 port: `9000`
- MinIO console port: `9001`

## Generation Checklist

Before returning a manifest:

1. Confirm the target component: PostgreSQL, Redis, or S3/MinIO.
2. Add `namespace: ${parameters.namespace}` to namespaced resources.
3. Match cluster and Service instance selector labels.
4. Match the backend Service name and port in the Ingress.
5. Use primary-only selectors for PostgreSQL.
6. Use `ReadWriteOnce` for component data PVC templates unless a different access mode is explicitly required.
7. Use `truenas-nfs` only when the cluster has that storage class.
8. Use `DoNotTerminate` for stateful data clusters.
9. Do not place passwords or account credentials in ConfigMaps or manifests.
10. Confirm whether NodePort access is intended before exposing a database port.
11. Confirm the complete Ingress hostname and DNS target.
12. Verify Kustomization resource paths and namespace transforms.
