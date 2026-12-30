# ⚙️ Enable OGX

This lab confirms that `qwen25-05b-llmd` is still serving and that the MaaS gateway can serve Gen AI Studio, then turns on the OpenShift AI 3.6 components an agent needs: the OGX Operator and the MCP lifecycle operator. Gen AI Studio is the dashboard surface for the same runtime.

## Confirm the models from Module 5

OGX reaches the models through the Gen AI Studio backend, and the backend calls them through the MaaS gateway. Confirm the model, the gateway listeners, and the optional external model before you change anything.

1. Confirm the inference service is `Ready`:

```bash
oc get llminferenceservice qwen25-05b-llmd -n project01-model-deploy
```

Expected output:

```text
NAME              URL                                                                 READY   REASON   AGE
qwen25-05b-llmd   https://maas.apps.<cluster-domain>/project01-model-deploy/qwen25-05b-llmd   True             20m
```

?> ✅ `READY` must be `True`. A value of `False` means the model pod is still starting or has failed. Check `oc get pods -n project01-model-deploy` and return to Module 5 before continuing.

2. Confirm that the MaaS gateway has both HTTPS listeners from [lab 5.1](/5-models-as-a-service/1-configure-maas.md). The backend calls `qwen25-05b-llmd` through `https-internal`. It calls Models-as-a-Service models through `https`, and it checks that listener's certificate.

```bash
oc get gateway maas-default-gateway -n openshift-ingress \
  -o jsonpath='{range .spec.listeners[*]}{.name}{" "}{.tls.certificateRefs[0].name}{"\n"}{end}'
```

Expected output on the workshop cluster:

```text
https cert-manager-ingress-cert
https-internal maas-default-gateway-service-tls
```

?> ✅ Both listeners are listed. When `https-internal` is missing, the Playground can't call `qwen25-05b-llmd`. When `https` uses `maas-default-gateway-service-tls`, the Playground can't call `gpt-oss-120b`. In both cases, apply the `Gateway` from lab 5.1 again.

3. Check whether `gpt-oss-120b` from [lab 5.6](/5-models-as-a-service/6-external-models-maas.md) is registered. Lab 5.6 is optional. This module uses `gpt-oss-120b` for the steps that create and change resources, because `qwen25-05b-llmd` only lists them reliably.

```bash
oc get maasmodelref gpt-oss-120b -n project01-model-deploy
oc get maassubscription gpt-oss-120b-demo -n models-as-a-service
```

?> 📎 When both objects exist, the Playground offers `gpt-oss-120b` next to `qwen25-05b-llmd`. When they don't exist, the read-only steps still work with `qwen25-05b-llmd`. The steps that create or change a Deployment, and the Gitea lab, are not reliable with that model.

4. Make the project visible in the OpenShift AI dashboard:

```bash
oc label namespace project01-model-deploy opendatahub.io/dashboard=true --overwrite
oc get namespace project01-model-deploy -o json | jq -r '.metadata.labels["opendatahub.io/dashboard"]'
```

?> ✅ The second command prints `true`.

## Enable OGX and the MCP lifecycle operator

The OGX Operator installs when `spec.components.ogx.managementState` is `Managed`. The OpenShift MCP server in the next lab is an `MCPServer`, which the MCP lifecycle operator reconciles.

1. In the OpenShift console, go to **Ecosystem** → **Installed Operators** → **Red Hat OpenShift AI** → **Data Science Cluster** → `default-dsc` → **YAML**.

2. Set these component states. On a DataScienceCluster v2 object, also set `llamastackoperator` to `Removed`. DataScienceCluster v3 has already dropped that field.

```yaml
spec:
  components:
    ogx:
      managementState: Managed
    mcplifecycleoperator:
      managementState: Managed
```

3. Apply the same change from the CLI:

```bash
oc patch datasciencecluster default-dsc --type=merge -p \
  '{"spec":{"components":{"ogx":{"managementState":"Managed"},"mcplifecycleoperator":{"managementState":"Managed"}}}}'
```

4. Wait until the DataScienceCluster returns to `Ready`:

```bash
oc get datasciencecluster default-dsc -o jsonpath='{.status.phase}{"\n"}'
```

Expected output:

```text
Ready
```

?> Reconciliation can sit in `Progressing` for a few minutes while the operators roll out. Run the command again until it prints `Ready`.

5. Confirm both operators are running:

```bash
oc get pods -n redhat-ods-applications -l app.kubernetes.io/name=opendatahub-ogx-operator
oc get pods -n redhat-ods-applications -l app.kubernetes.io/name=mcp-lifecycle-operator
oc get crd ogxservers.ogx.io mcpservers.mcp.x-k8s.io
```

?> ✅ Each `oc get pods` lists a pod with `READY` `1/1` and `STATUS` `Running`. The CRD list includes `ogxservers.ogx.io` and `mcpservers.mcp.x-k8s.io`.

```text
NAME                                  READY   STATUS    RESTARTS   AGE
opendatahub-ogx-operator-756b547b99-x82hc   1/1     Running   0          19h

NAME                                          READY   STATUS    RESTARTS   AGE
mcp-lifecycle-operator-6b8c7d5f4-xxxxx        1/1     Running   0          2m

NAME                      CREATED AT
ogxservers.ogx.io         2026-12-17T20:54:44Z
mcpservers.mcp.x-k8s.io   2026-12-18T16:33:32Z
```

## Confirm Gen AI Studio

Gen AI Studio is enabled by default in OpenShift AI 3.6. The Playground entry is shown when the OGX Operator is installed. Confirm the dashboard flag before the agent lab opens the playground.

1. Read the flag:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o json | jq -r '.spec.dashboardConfig.genAiStudio // "unset"'
```

?> ✅ `true` or `unset` both leave Gen AI Studio on. The default for an unset flag is `true`.

2. When the command prints `false`, turn the feature on:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"genAiStudio":true}}}'
```

3. In the OpenShift AI dashboard, confirm the left navigation contains **Gen AI studio**. The **Playground** item is listed under it.

?> The dashboard pod picks up `OdhDashboardConfig` within a minute. Reload the page when the menu is still the previous one.
