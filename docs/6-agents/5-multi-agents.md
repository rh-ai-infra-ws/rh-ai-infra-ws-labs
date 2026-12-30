# 🔀 Gitea to OpenShift

This lab adds a second system to the agent you already have. Gitea stores an application request. The Gitea MCP server reads that file. The OpenShift MCP server from the previous labs creates the Deployment. One Playground turn calls those servers in that order.

Use the OpenShift AI dashboard from the previous lab, signed in as the same user, with the project **project01-model-deploy** selected. The model is `gpt-oss-120b` with the subscription `gpt-oss-120b-demo`, as in the previous lab. `qwen25-05b-llmd` rarely completes this two-step workflow. The OpenShift MCP server stays `openshift-mcp-server`.

## Deploy Gitea

Gitea runs in its own project, `gitea`, with SQLite on a volume. The rootless image writes its data as uid 1000, so the ServiceAccount is allowed to run as that user. Students sign in to the Gitea page as `gitea-lab`.

1. Create the project and the ServiceAccount, then allow that account to run as uid 1000:

```bash
oc apply -f- << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: gitea
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: gitea
  namespace: gitea
EOF
oc adm policy add-scc-to-user anyuid -z gitea -n gitea
```

?> ✅ The policy command prints `clusterrole.rbac.authorization.k8s.io/system:openshift:scc:anyuid added: "gitea"`. When it reports that the binding already exists, continue.

2. Read the cluster domain and deploy Gitea. The route host is `gitea-gitea.<cluster-domain>`.

```bash
CLUSTER_DOMAIN=$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')
oc apply -f- << EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: gitea-data
  namespace: gitea
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gitea
  namespace: gitea
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gitea
  template:
    metadata:
      labels:
        app: gitea
    spec:
      serviceAccountName: gitea
      securityContext:
        runAsUser: 1000
        fsGroup: 1000
      containers:
        - name: gitea
          image: docker.gitea.com/gitea:1.25.5-rootless
          ports:
            - name: http
              containerPort: 3000
          env:
            - name: GITEA__database__DB_TYPE
              value: sqlite3
            - name: GITEA__database__PATH
              value: /var/lib/gitea/data/gitea.db
            - name: GITEA__server__HTTP_PORT
              value: "3000"
            - name: GITEA__server__DOMAIN
              value: gitea-gitea.$CLUSTER_DOMAIN
            - name: GITEA__server__ROOT_URL
              value: https://gitea-gitea.$CLUSTER_DOMAIN
            - name: GITEA__server__DISABLE_SSH
              value: "true"
            - name: GITEA__server__START_SSH_SERVER
              value: "false"
            - name: GITEA__service__DISABLE_REGISTRATION
              value: "true"
            - name: GITEA__security__INSTALL_LOCK
              value: "true"
            - name: GITEA__security__SECRET_KEY
              value: gitea-lab-secret
            - name: GITEA__security__INTERNAL_TOKEN
              value: gitea-lab-internal
          volumeMounts:
            - name: data
              mountPath: /var/lib/gitea
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: "1"
              memory: 1Gi
          startupProbe:
            httpGet:
              path: /api/healthz
              port: http
            periodSeconds: 10
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /api/healthz
              port: http
            periodSeconds: 10
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: gitea-data
---
apiVersion: v1
kind: Service
metadata:
  name: gitea
  namespace: gitea
spec:
  selector:
    app: gitea
  ports:
    - name: http
      port: 3000
      targetPort: http
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: gitea
  namespace: gitea
spec:
  to:
    name: gitea
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
EOF
```

3. Wait until the pod is ready and print the Gitea address:

```bash
oc rollout status deployment/gitea -n gitea --timeout=180s
oc get route gitea -n gitea -o jsonpath='https://{.spec.host}{"\n"}'
```

?> ✅ The rollout reports success. Open that address in a browser. The sign-in page is Gitea. The first start creates the SQLite database and can take a minute. A pending volume means the cluster has no default storage class that can bind a 2Gi `ReadWriteOnce` claim.

## Store the application request

The request is one file in a repository. The agent reads this file later and copies its values into a Deployment. The owner is `gitea-lab`, the repository is `apps`, and the path is `catalog/app.yaml`.

1. Create the administrator and an API token. The token command prints the token once.

```bash
oc exec -n gitea deploy/gitea -- gitea admin user create \
  --admin --username gitea-lab --password gitea-lab \
  --email gitea-lab@example.com --must-change-password=false
GITEA_TOKEN=$(oc exec -n gitea deploy/gitea -- gitea admin user generate-access-token \
  --username gitea-lab --token-name mcp --scopes all --raw)
echo "$GITEA_TOKEN"
```

?> ✅ The create command reports that the user was created. When it reports that the user already exists, continue. Keep `$GITEA_TOKEN` in this shell. A second run of `generate-access-token` with the name `mcp` fails because that token name is already used. Create the secret in the next section from the token you already saved, or pick a new `--token-name`.

2. Create the repository and commit the request. The route uses the cluster certificate, so `curl` skips verification.

```bash
GITEA_HOST=$(oc get route gitea -n gitea -o jsonpath='https://{.spec.host}')
curl -sk -H "Authorization: token ${GITEA_TOKEN}" -H 'Content-Type: application/json' \
  -d '{"name":"apps","private":false,"auto_init":true,"default_branch":"main"}' \
  "${GITEA_HOST}/api/v1/user/repos"
FILE=$(cat << 'YAML'
name: gitea-app
namespace: project01-model-deploy
image: registry.access.redhat.com/ubi9/httpd-24
replicas: 1
cpu: 50m
memory: 64Mi
YAML
)
CONTENT=$(printf '%s' "$FILE" | base64 | tr -d '\n')
curl -sk -H "Authorization: token ${GITEA_TOKEN}" -H 'Content-Type: application/json' \
  -d "{\"message\":\"Add the application request\",\"branch\":\"main\",\"content\":\"${CONTENT}\"}" \
  "${GITEA_HOST}/api/v1/repos/gitea-lab/apps/contents/catalog/app.yaml"
```

?> ✅ The second response includes `"path":"catalog/app.yaml"`. A repository response of `409` means `apps` already exists. Continue with the file request. Sign in to the Gitea page as `gitea-lab` / `gitea-lab` and open **gitea-lab/apps**. The file `catalog/app.yaml` shows `name: gitea-app` and the image `registry.access.redhat.com/ubi9/httpd-24`.

## Deploy the Gitea MCP server

The server runs in `project01-model-deploy`, next to the OpenShift MCP server. The image tag is pinned to `1.10.0`. Newer tags changed the arguments of `get_file_contents`, and the workflow prompt below is written for this version. The image starts `/app/gitea-mcp` from its `CMD` and has no `ENTRYPOINT`. `MCP_MODE=http` selects HTTP on port 8080. Flags in `arguments` would replace that binary, and the pod would fail looking for an executable named `-t`. Read-only mode keeps the write tools off. The Playground still sends a token for this server, and that token is the Gitea token from the previous section. The same token is stored for the server process.

1. Stay in the shell where `GITEA_TOKEN` is set. Store the token and deploy the server:

```bash
oc create secret generic gitea-mcp-token -n project01-model-deploy \
  --from-literal=token="${GITEA_TOKEN}" \
  --dry-run=client -o yaml | oc apply -f-
oc apply -f- << 'EOF'
apiVersion: mcp.x-k8s.io/v1beta1
kind: MCPServer
metadata:
  name: gitea-mcp-server
  namespace: project01-model-deploy
  annotations:
    mcp.opendatahub.io/catalog-server: gitea-mcp-server
    mcp.opendatahub.io/display-name: MCP server for Gitea
spec:
  source:
    type: ContainerImage
    containerImage:
      ref: docker.gitea.com/gitea-mcp-server:1.10.0
  config:
    port: 8080
    path: /mcp
    env:
      - name: MCP_MODE
        value: http
      - name: GITEA_HOST
        value: http://gitea.gitea.svc.cluster.local:3000
      - name: GITEA_READONLY
        value: "true"
      - name: GITEA_ACCESS_TOKEN
        valueFrom:
          secretKeyRef:
            name: gitea-mcp-token
            key: token
  network:
    ingressFrom:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: redhat-ods-applications
        podSelector:
          matchLabels:
            app.kubernetes.io/name: mcp-lifecycle-operator
            control-plane: controller-manager
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: redhat-ods-applications
        podSelector:
          matchLabels:
            app.kubernetes.io/name: gen-ai
      - podSelector: {}
  runtime:
    replicas: 1
    resources:
      requests:
        cpu: 50m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 256Mi
    health:
      readinessProbe:
        httpGet:
          path: /healthz
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 10
EOF
```

2. Confirm the server:

```bash
oc get mcpserver gitea-mcp-server -n project01-model-deploy
oc get pods -n project01-model-deploy -l mcp-server=gitea-mcp-server
```

?> ✅ The MCPServer is listed and the pod reaches `Running`. The first start pulls `docker.gitea.com/gitea-mcp-server:1.10.0`. In the dashboard, **AI hub** → **MCP servers** → **Deployments** lists **MCP server for Gitea** for `project01-model-deploy`.

## Register the server with Gen AI Studio

Gen AI Studio already has the ConfigMap `gen-ai-aa-mcp-servers`. This step adds the key `Gitea-MCP-Server` and leaves `OpenShift-MCP-Server` in place.

1. Add the key:

```bash
oc patch configmap gen-ai-aa-mcp-servers -n redhat-ods-applications --type=merge -p \
  '{"data":{"Gitea-MCP-Server":"{\"url\":\"http://gitea-mcp-server.project01-model-deploy.svc.cluster.local:8080/mcp\",\"description\":\"Gitea tools: read repositories and file contents.\"}"}}'
oc get configmap gen-ai-aa-mcp-servers -n redhat-ods-applications \
  -o json | jq -r '.data | keys[]'
```

?> ✅ The keys include `Gitea-MCP-Server` and `OpenShift-MCP-Server`. Reload **Gen AI studio** → **AI asset endpoints**. Both names are listed under MCP servers.

## Run the workflow

The Playground calls Gitea first and OpenShift second. Each server has its own access token. With `gpt-oss-120b` the whole turn usually takes 10 to 30 seconds.

1. Go to **Gen AI studio** → **Playground**. Open **Settings** and select the **MCP** tab.

2. Create a fresh OpenShift token, and read the Gitea token from the secret created earlier. A new shell does not keep `$GITEA_TOKEN`.

```bash
oc create token openshift-mcp -n project01-model-deploy --duration=8h
GITEA_TOKEN=$(oc get secret gitea-mcp-token -n project01-model-deploy -o jsonpath='{.data.token}' | base64 -d)
GITEA_HOST=$(oc get route gitea -n gitea -o jsonpath='https://{.spec.host}')
curl -sk -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: token ${GITEA_TOKEN}" \
  "${GITEA_HOST}/api/v1/user"
```

?> ✅ The OpenShift command prints one token. The Gitea check prints `200`. Paste that Gitea value into **Gitea-MCP-Server**.

3. Select **OpenShift-MCP-Server**. In **Authorize MCP server**, paste the `openshift-mcp` token into **Access token** and click **Authorize**. Select **Gitea-MCP-Server**. Paste the secret value, `$GITEA_TOKEN`, into **Access token** and click **Authorize**. Each **Access token** field contains only that token text, with no `Bearer` prefix.

4. Click **View tools** for each server.

?> ✅ **Gitea-MCP-Server** includes `get_file_contents`. **OpenShift-MCP-Server** includes `resources_create_or_update`. An empty list means the Playground cannot reach that server. Toggle the server off and on, then open **View tools** again so the Playground reloads the list.

5. On the **Model** tab, select `gpt-oss-120b` and the subscription `gpt-oss-120b-demo`.

6. Open the **Prompt** tab and replace the instructions with this text. `withLines` makes `get_file_contents` return the file as plain text lines. Without it, this server version returns the file base64-encoded, and the model can misread values such as the CPU request.

```text
You run a two-step workflow. Use one tool call at a time. After a tool returns, use its result for the next call. If a tool returns an error, say the error and call that tool again with a corrected argument. Claim the Deployment exists only after resources_create_or_update returns success.

Step 1. Call get_file_contents on Gitea-MCP-Server. Set owner to gitea-lab, repo to apps, path to catalog/app.yaml, ref to main, and withLines to true. With withLines, the content field lists each line of the file as plain text. Read name, namespace, image, replicas, cpu, and memory from those lines.

Step 2. Call resources_create_or_update on OpenShift-MCP-Server. Its resource argument is YAML text. Fill in this template with the values from the file and change nothing else:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: NAME
  namespace: NAMESPACE
spec:
  replicas: REPLICAS
  selector:
    matchLabels:
      app: NAME
  template:
    metadata:
      labels:
        app: NAME
    spec:
      containers:
      - name: NAME
        image: IMAGE
        resources:
          requests:
            cpu: CPU
            memory: MEMORY

Do not add securityContext or any other field that is not in the template. Keep the image string unchanged. Skip resources_delete, pods_delete, pods_exec, and configuration_view.
```

7. Send this message:

```text
Read the application request in the Gitea repository and create that Deployment on OpenShift.
```

?> ✅ The Playground shows `get_file_contents` and then `resources_create_or_update`. The file content includes `gitea-app` and `registry.access.redhat.com/ubi9/httpd-24`. Confirm the Deployment:

```bash
oc get deployment gitea-app -n project01-model-deploy \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}{.spec.template.spec.containers[0].resources.requests}{"\n"}'
oc get pods -n project01-model-deploy -o name | grep gitea-app
```

The image is `registry.access.redhat.com/ubi9/httpd-24`, the requests are `{"cpu":"50m","memory":"64Mi"}`, and a `gitea-app` pod moves to `Running`.

?> The model may retry `resources_create_or_update` after an error. That retry is expected, and the last call decides the result. When the reply has no tool call, or the Playground shows `[server_error]`, confirm the model is `gpt-oss-120b` and send the same sentence again. `oc get deployment gitea-app -n project01-model-deploy` is the record of whether the file became a Deployment.

8. Save this setup as a second agent. In the settings panel, click **Save as new agent**. Set the name to `Gitea to OpenShift`. Set the description to `Reads catalog/app.yaml from Gitea and creates the Deployment with the OpenShift MCP server`. Click **Save**.

?> ✅ **Gen AI studio** → **AI asset endpoints** → **Agents** lists **OpenShift assistant** from the previous lab and **Gitea to OpenShift**.

## When the workflow stops

| What you see | What to check |
| --- | --- |
| The Gitea pod stays at `ContainerCreating` or restarts with a permission error | The ServiceAccount is `gitea` and `anyuid` is bound to it in the `gitea` project. The pod `runAsUser` and `fsGroup` are `1000`. |
| The Gitea route returns 503 | `oc get pods -n gitea` shows the container ready. `/api/healthz` is the probe path. The volume must be bound. |
| The pod reports `executable file -t not found` | Remove `spec.config.arguments`. The image command is `/app/gitea-mcp`. HTTP mode is `MCP_MODE=http`. Apply the manifest again. |
| **MCP server for Gitea** stays pending | The image is `docker.gitea.com/gitea-mcp-server:1.10.0`. An image-pull error means the cluster cannot pull from `docker.gitea.com`. The readiness path is `/healthz` on port `8080`. |
| **Authorize** or **View tools** times out for Gitea | The Playground runs as `gen-ai` in `redhat-ods-applications`. The `MCPServer` ingress rule selects that label. The URL is `http://gitea-mcp-server.project01-model-deploy.svc.cluster.local:8080/mcp`. |
| **Authorization failed. Try again.** on **Gitea-MCP-Server** | **Access token** is the value in secret `gitea-mcp-token`. The check `GET /api/v1/user` with `Authorization: token` returns `200`. The `openshift-mcp` token goes in the **OpenShift-MCP-Server** dialog. |
| `get_file_contents` returns 401 or an empty repository | **Access token** for **Gitea-MCP-Server** is the Gitea token, and **Access token** for **OpenShift-MCP-Server** is the `openshift-mcp` token. The file path is `catalog/app.yaml` in `gitea-lab/apps`. |
| `resources_create_or_update` returns `Error (code 1)` | The **Prompt** tab still has the two-step instructions, including the Deployment YAML template, and the model is `gpt-oss-120b`. Send the same sentence again. |
| `get_file_contents` returns the repository root instead of `catalog/app.yaml` | The Gitea MCP image is not `1.10.0`. Version 1.10.0 requires `path`. Newer tags make it optional, and the model can leave it out. Set `spec.source.containerImage.ref` back to `docker.gitea.com/gitea-mcp-server:1.10.0`. |
| The Deployment has the wrong CPU or memory | The prompt must set `withLines` to `true`. Without it the file arrives base64-encoded. Delete the Deployment with `oc delete deployment gitea-app -n project01-model-deploy` and send the sentence again. |
| `gitea-app` stays pending | The image is `registry.access.redhat.com/ubi9/httpd-24`. Read the pod events with `oc describe deployment gitea-app -n project01-model-deploy`. |
