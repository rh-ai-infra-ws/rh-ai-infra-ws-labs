# 🌐 Add an External Model to Models-as-a-Service

This lab publishes a second model through the same MaaS gateway. The model is `gpt-oss-120b`, served outside the cluster by the Models-as-a-Service endpoint at `https://maas-rhdp.apps.maas.redhatworkshops.io/v1`. `qwen25-05b-llmd` from the previous labs keeps running, and its objects do not change. Clients choose a model with the `model` field.

Your instructor gives you an API key for the external endpoint. The key stays in a Secret. The gateway adds it to each request it forwards, so clients call `gpt-oss-120b` with an OpenShift token or a MaaS API key, as they call `qwen25-05b-llmd`.

## What this procedure creates

| Object | Name | Namespace | Purpose |
|--------|------|-----------|---------|
| Secret | `external-maas-api-key` | `project01-model-deploy` | Holds the external endpoint API key under `api-key` |
| ExternalProvider | `external-maas` | `project01-model-deploy` | The external endpoint, its API type, and the Secret |
| ExternalModel | `gpt-oss-120b` | `project01-model-deploy` | The model name clients send, bound to the provider |
| MaaSModelRef | `gpt-oss-120b` | `project01-model-deploy` | Registers the model with MaaS |
| MaaSSubscription | `gpt-oss-120b-demo` | `models-as-a-service` | Token limit for `system:authenticated:oauth` |
| MaaSAuthPolicy | `gpt-oss-120b-auth` | `models-as-a-service` | Allows `system:authenticated:oauth` to call the model |

The MaaS controllers create the HTTP route, the Kuadrant policies, and the TLS connection to the external endpoint.

?> 📎 OpenShift AI 3.6 defines `ExternalModel` in two API groups. This lab uses `inference.opendatahub.io/v1alpha1`. The older `maas.opendatahub.io/v1alpha1` kind is deprecated, and 3.6 rejects new objects of that kind. Use the full resource name with `oc get`, for example `externalmodels.inference.opendatahub.io`.

## Check the external endpoint

1. Store your API key in the shell. Replace the placeholder with the key from your instructor:

```bash
export EXTERNAL_MAAS_API_KEY='<your-api-key>'
```

2. List the models that the key can reach:

```bash
curl -s https://maas-rhdp.apps.maas.redhatworkshops.io/v1/models \
  -H "Authorization: Bearer ${EXTERNAL_MAAS_API_KEY}" | jq -r '.data[].id'
```

?> ✅ The list includes `gpt-oss-120b`. A `key_model_access_denied` error means the key is limited to other models. Ask your instructor for a key that includes `gpt-oss-120b`.

## Create the provider

1. Store the key in the model project. The Secret key must be `api-key`:

```bash
oc create secret generic external-maas-api-key -n project01-model-deploy \
  --from-literal=api-key="${EXTERNAL_MAAS_API_KEY}" \
  --dry-run=client -o yaml | oc apply -f-
```

2. Create the provider. The endpoint speaks the OpenAI Chat Completions API, so the provider type is `openai`. `endpoint` is the host name only, without `https://` or a path:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: inference.opendatahub.io/v1alpha1
kind: ExternalProvider
metadata:
  name: external-maas
  namespace: project01-model-deploy
spec:
  provider: openai
  endpoint: maas-rhdp.apps.maas.redhatworkshops.io
  auth:
    type: apikey
    secretRef:
      name: external-maas-api-key
EOF
```

3. Check the provider:

```bash
oc get externalproviders.inference.opendatahub.io external-maas -n project01-model-deploy
```

Expected output:

```text
NAME            PROVIDER   ENDPOINT                                 PHASE   AGE
external-maas   openai     maas-rhdp.apps.maas.redhatworkshops.io   Ready   30s
```

## Register the model

1. Create the external model and register it with MaaS. `targetModel` is the model name at the external endpoint. Clients send `metadata.name`, which is the same string, so the gateway does not translate the request:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: inference.opendatahub.io/v1alpha1
kind: ExternalModel
metadata:
  name: gpt-oss-120b
  namespace: project01-model-deploy
spec:
  externalProviderRefs:
    - ref:
        name: external-maas
      targetModel: gpt-oss-120b
      apiFormat: openai-chat
      path: /v1/chat/completions
---
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSModelRef
metadata:
  name: gpt-oss-120b
  namespace: project01-model-deploy
spec:
  modelRef:
    kind: ExternalModel
    name: gpt-oss-120b
EOF
```

2. Check the model and both model references:

```bash
oc get externalmodels.inference.opendatahub.io gpt-oss-120b -n project01-model-deploy
oc get maasmodelref -n project01-model-deploy
```

Expected output:

```text
NAME           PHASE   AGE
gpt-oss-120b   Ready   30s

NAME              PHASE   ENDPOINT                                  HTTPROUTE                                  GATEWAY                AGE
gpt-oss-120b      Ready   https://maas.apps.<cluster-domain>        external-model-gpt-oss-120b-<hash>         maas-default-gateway   30s
qwen25-05b-llmd   Ready   https://maas.apps.<cluster-domain>/       qwen25-05b-llmd-kserve-route               maas-default-gateway   1h
```

?> ✅ Both references are `Ready`. `qwen25-05b-llmd` keeps its own route.

## Create the subscription and the authorization policy

1. Create a subscription for `system:authenticated:oauth`. The limit is 100,000 tokens per minute, because every token is billed by the external endpoint:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSSubscription
metadata:
  name: gpt-oss-120b-demo
  namespace: models-as-a-service
spec:
  owner:
    groups:
      - name: system:authenticated:oauth
  tokenMetadata:
    costCenter: na
    organizationId: na
  modelRefs:
    - name: gpt-oss-120b
      namespace: project01-model-deploy
      tokenRateLimits:
        - limit: 100000
          window: 1m
EOF
```

2. Allow the same group to call the model:

```bash
cat << 'EOF' | oc apply -f-
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSAuthPolicy
metadata:
  name: gpt-oss-120b-auth
  namespace: models-as-a-service
spec:
  subjects:
    groups:
      - name: system:authenticated:oauth
  modelRefs:
    - name: gpt-oss-120b
      namespace: project01-model-deploy
EOF
```

3. Confirm that both models have an active subscription and policy:

```bash
oc get maassubscription,maasauthpolicy -n models-as-a-service
```

Expected output:

```text
NAME                                                        PHASE    PRIORITY   AGE
maassubscription.maas.opendatahub.io/gpt-oss-120b-demo      Active   0          30s
maassubscription.maas.opendatahub.io/qwen25-05b-llmd-demo   Active   0          1h

NAME                                                      PHASE    AGE
maasauthpolicy.maas.opendatahub.io/gpt-oss-120b-auth      Active   30s
maasauthpolicy.maas.opendatahub.io/qwen25-05b-llmd-auth   Active   1h
```

## Call the model with an OpenShift token

The external model is routed by the `model` field, so the request goes to `/v1/chat/completions` on the gateway host.

1. List the models behind the gateway:

```bash
CLUSTER_DOMAIN=$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')
HOST="https://maas.${CLUSTER_DOMAIN}"
TOKEN=$(oc whoami -t)

curl -ksS "${HOST}/v1/models" -H "Authorization: Bearer ${TOKEN}" | jq -r '.data[].id'
```

Expected output:

```text
gpt-oss-120b
publishers/project01-model-deploy/models/qwen25-05b-llmd
```

2. Send a chat request:

```bash
curl -ksS -X POST "${HOST}/v1/chat/completions" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-oss-120b",
    "messages": [{"role": "user", "content": "What is OpenShift? Answer in one sentence."}],
    "max_tokens": 300
  }' | jq '{model, content: .choices[0].message.content, usage}'
```

?> ✅ `model` is `gpt-oss-120b`, `content` is one sentence about OpenShift, and `usage` reports the token counts. The gateway needs up to a minute to load the new route. An `Internal Server Error.` right after the objects turn `Ready` means the route is still loading. Send the request again.

## Call the model with an API key

1. Create a key bound to the new subscription. It expires in one hour:

```bash
API_KEY_GPT=$(curl -ksS -X POST "${HOST}/maas-api/v1/api-keys" \
  -H "Authorization: Bearer $(oc whoami -t)" \
  -H "Content-Type: application/json" \
  -d '{"name":"gpt-oss-key","expiresIn":"1h","subscription":"gpt-oss-120b-demo"}' | jq -er .key)
echo "${API_KEY_GPT}" | grep -q '^sk-oai-' && echo "API key created"
```

?> ✅ The command prints `API key created`.

2. Ask the model to call a tool. The tool definition has the same name and arguments as the Gitea tool in Module 6:

```bash
curl -ksS -X POST "${HOST}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY_GPT}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-oss-120b",
    "messages": [{"role": "user", "content": "Read file catalog/app.yaml in repo gitea-lab/apps on branch main"}],
    "tools": [{"type": "function", "function": {
      "name": "get_file_contents",
      "description": "Read a file from a Gitea repository",
      "parameters": {"type": "object", "properties": {
        "owner": {"type": "string"}, "repo": {"type": "string"},
        "filePath": {"type": "string"}, "ref": {"type": "string"}},
        "required": ["owner", "repo", "filePath"]}}}],
    "tool_choice": "auto"
  }' | jq -c '{finish: .choices[0].finish_reason, call: .choices[0].message.tool_calls[0].function}'
```

?> ✅ `finish` is `tool_calls`, and `call` names `get_file_contents` with `owner` `gitea-lab`, `repo` `apps`, and `filePath` `catalog/app.yaml`. The model returns the call; the client runs the tool.

3. The key belongs to `gpt-oss-120b-demo` only. A call to `qwen25-05b-llmd` with the same key is refused:

```bash
curl -ksS -o /dev/null -w "%{http_code}\n" -X POST "${HOST}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY_GPT}" \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen25-05b-llmd", "messages": [{"role": "user", "content": "hi"}], "max_tokens": 5}'
```

?> ✅ The command prints `404`. Use a key bound to `qwen25-05b-llmd-demo` for that model, as in the previous labs.

?> 📎 The path-based URL also works for the external model: `${HOST}/project01-model-deploy/gpt-oss-120b/v1/chat/completions`.

## Confirm that qwen25-05b-llmd is unchanged

1. Call `qwen25-05b-llmd` on its inference URL with your OpenShift token:

```bash
MODEL_URL=$(oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy -o jsonpath='{.status.url}')
curl -ksS -o /dev/null -w "%{http_code}\n" -X POST "${MODEL_URL}/v1/chat/completions" \
  -H "Authorization: Bearer $(oc whoami -t)" \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen25-05b-llmd", "messages": [{"role": "user", "content": "hi"}], "max_tokens": 10}'
```

?> ✅ The command prints `200`.

## When a call fails

| What you see | What to check |
|--------------|---------------|
| The `ExternalProvider` stays out of `Ready` | Secret `external-maas-api-key` is in `project01-model-deploy` and has the key `api-key`. `endpoint` has no scheme and no path. |
| The `ExternalModel` is `Failed` with reason `APITranslationDisabled` | `targetModel` differs from `metadata.name`. Keep both as `gpt-oss-120b`. |
| `Internal Server Error.` from the gateway | The route is still loading. Wait a minute and send the request again. When it persists, read `oc get externalmodels.inference.opendatahub.io gpt-oss-120b -n project01-model-deploy -o yaml` and the provider status. |
| `401` or `403` with an OpenShift token | The `MaaSAuthPolicy` and the `MaaSSubscription` both name `system:authenticated:oauth`. Service-account tokens are not in that group. |
| The response body reports an invalid key or `key_model_access_denied` | The key in the Secret is wrong, expired, or not allowed to use `gpt-oss-120b`. Run the `curl` check in **Check the external endpoint** with the same key, then create the Secret again. |
| `gpt-oss-120b` is missing from `/v1/models` | The `MaaSModelRef` is `Ready`, and the user has an active subscription for it. |
