---
name: openwebui-github-mcp-k8s
description: Deploys and connects the official Go-based GitHub MCP server (github/github-mcp-server) to Open WebUI in Kubernetes using mcpo, an initContainer binary copy pattern, and Kubernetes Secrets.
---

# Open WebUI GitHub MCP Setup (Kubernetes)

This skill deploys GitHub's official Go-based Model Context Protocol server (`ghcr.io/github/github-mcp-server`) alongside Open WebUI in a Kubernetes cluster. It avoids the deprecated `@modelcontextprotocol/server-github` npm package and avoids Docker-in-Docker by extracting the standalone Go binary via an `initContainer`.

## When to Use

Use this skill when the user asks to:
- "Set up GitHub MCP in Open WebUI on Kubernetes"
- "Deploy mcpo with github-mcp-server in k8s"
- "Pass a Kubernetes Secret to GitHub MCP in Open WebUI"
- "Configure internal cluster DNS for Open WebUI MCP tools"

## Prerequisites

- A running Kubernetes cluster with Open WebUI deployed.
- Administrator access to Open WebUI.
- A **GitHub Personal Access Token (PAT)** (Classic or Fine-grained) with required scopes (`repo`, `read:org`, `read:user`).

## How to Run

### Step 1: Create the Kubernetes Secret and ConfigMap

1. Create a `Secret` containing your GitHub PAT and an internal API key to secure `mcpo` inside the cluster (replace `<namespace>` with your Open WebUI namespace):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: github-mcp-secrets
  namespace: <namespace>
type: Opaque
stringData:
  GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_your_token_here"
  MCPO_API_KEY: "your-internal-mcpo-secret"
```

2. Create a `ConfigMap` for `mcpo` pointing to `/shared-bin/github-mcp-server` (which the `initContainer` will populate). Because `mcpo` inherits container environment variables, you do not need to hardcode the GitHub token in the JSON:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mcpo-config
  namespace: <namespace>
data:
  config.json: |
    {
      "mcpServers": {
        "github": {
          "command": "/shared-bin/github-mcp-server",
          "args": [
            "stdio",
            "--toolsets",
            "repos,issues,pull_requests"
          ]
        }
      }
    }
```

### Step 2: Deploy `mcpo` with the Binary-Copy `initContainer`

Deploy `mcpo` and expose it via a `ClusterIP` Service. The `initContainer` copies `/github-mcp-server` from the official GitHub image into an `emptyDir` volume mounted at `/shared-bin`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mcpo-github
  namespace: <namespace>
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mcpo-github
  template:
    metadata:
      labels:
        app: mcpo-github
    spec:
      initContainers:
        - name: copy-github-mcp
          image: ghcr.io/github/github-mcp-server:latest
          command: ["cp", "/github-mcp-server", "/shared-bin/github-mcp-server"]
          volumeMounts:
            - name: shared-bin
              mountPath: /shared-bin
      containers:
        - name: mcpo
          image: ghcr.io/open-webui/mcpo:main
          args:
            - "--host"
            - "0.0.0.0"
            - "--port"
            - "8000"
            - "--api-key"
            - "\$(MCPO_API_KEY)"
            - "--config"
            - "/app/config/config.json"
          envFrom:
            - secretRef:
                name: github-mcp-secrets
          ports:
            - containerPort: 8000
          volumeMounts:
            - name: shared-bin
              mountPath: /shared-bin
            - name: mcpo-config
              mountPath: /app/config
      volumes:
        - name: shared-bin
          emptyDir: {}
        - name: mcpo-config
          configMap:
            name: mcpo-config
---
apiVersion: v1
kind: Service
metadata:
  name: mcpo-github
  namespace: <namespace>
spec:
  selector:
    app: mcpo-github
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
  type: ClusterIP
```

Apply the manifests with `kubectl apply -f <filename>.yaml`.

### Step 3: Register the Cluster Service in Open WebUI

1. Open Open WebUI as an administrator and navigate to **Admin Panel > Settings > Integrations** (or **External Tool Servers**).
2. Click **+ (Add Connection)** and configure:
   - **Type:** `OpenAPI`
   - **URL:** `http://mcpo-github.<namespace>.svc.cluster.local:8000/github` *(Note: Must include the `/github` subpath matching the key in `config.json`.)*
   - **Auth:** `Bearer`
   - **Token:** The `MCPO_API_KEY` value from your Kubernetes Secret.
3. Click **Save**.

### Step 4: Enable the Tool in Chat or Workspace Models

1. **Per chat:** Click the **+** icon in the chat input bar and toggle on **github**.
2. **Per model/persona:** Go to **Workspace > Models**, edit your target model, check **github** under **Tools**, and save.
3. **Function Calling mode:** If tool calls fail to fire reliably, open **Advanced Parameters** on the model/chat and switch **Function Calling** from `Default` to `Native`.
