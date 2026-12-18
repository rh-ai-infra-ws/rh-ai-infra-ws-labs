# 🧠 Agents with OGX

## Introduction to agents on OpenShift AI

OGX is the agent runtime in Red Hat OpenShift AI 3.6. It replaces Llama Stack. An `OGXServer` custom resource (`ogx.io/v1beta1`) deploys one server that exposes OpenAI-compatible inference and the Responses API. The Responses API runs the tool-calling loop: the model can request a tool, OGX executes it, and the model continues with the tool result.

This module connects that runtime to `qwen25-05b-llmd`, the `LLMInferenceService` deployed in Module 5, and runs one agent turn against a Model Context Protocol (MCP) server. Gen AI Studio is the dashboard surface for the same model and tools.

## Key capabilities

**Responses API** 🔁

`POST /v1/responses` combines inference and tools in one call. The lab registers the ticketing MCP server on that request and reads the returned tool calls and assistant message.

**Remote vLLM provider** 🔌

OGX forwards inference to an OpenAI-compatible vLLM endpoint. This module sets `VLLM_URL` to the in-cluster workload Service of `qwen25-05b-llmd` (`qwen25-05b-llmd-kserve-workload-svc` on port 8000). The MaaS gateway from Module 5 remains the governed path for direct client calls.

**Tool calling on the served model** 🛠️

Qwen2.5 emits tool calls in the Hermes format. The lab adds `--enable-auto-tool-choice` and `--tool-call-parser=hermes` to the existing `LLMInferenceService` so vLLM returns structured tool calls.

**MCP servers** 🎫

The MCP lifecycle operator runs an `MCPServer`. The lab deploys Hospital IT Ticketing, which exposes `list_tickets`, `get_ticket`, `create_ticket`, and `update_ticket`. Gen AI Studio discovers the same server from the `gen-ai-aa-mcp-servers` ConfigMap in `redhat-ods-applications`.

**Gen AI Studio** 🧪

Gen AI Studio is generally available in OpenShift AI 3.6. The playground, prompt management, AI asset endpoints, inline retrieval-augmented generation, and ConfigMap-defined MCP servers are enabled by default. The lab labels `qwen25-05b-llmd` as an AI asset and opens it in the playground with the ticketing server attached.

**PostgreSQL state** 🗄️

OGX stores responses and conversations in PostgreSQL. The lab creates database `ogx` and role `ogx` on the PostgreSQL 16 instance from Module 5. The `maas` role cannot create roles; the container administrator role `postgres` does.

## When to use OGX

| **Use an OGX agent** | **Call the model endpoint directly** |
| --- | --- |
| The application needs a tool-calling loop or an MCP server | A single chat completion is enough |
| Conversation and response state should persist in PostgreSQL | The client keeps its own history |
| Testers work in the Gen AI Studio playground | The client already has the MaaS URL and a token or API key |
| Several tools should be attached to one model without changing the model server | The model is consumed only through the MaaS gateway |

## Architecture

The agent workloads in this module run in `project01-model-deploy`, next to the model from Module 5.

```text
project01-model-deploy
  qwen25-05b-llmd          LLMInferenceService (Module 5, vLLM on CPU)
       ^
       |  https://qwen25-05b-llmd-kserve-workload-svc:8000/v1
       |
  qwen-agents              OGXServer  --->  postgres.maas-postgres:5432/ogx
       |
       |  http://mcp-ticketing:8080/mcp
       v
  mcp-ticketing            MCPServer (list, get, create, update ticket)
```

Gen AI Studio reads MCP servers from `gen-ai-aa-mcp-servers` in `redhat-ods-applications` and lists `qwen25-05b-llmd` after it is labeled `opendatahub.io/genai-asset=true`.

?> The folders `rhoai/` and `milvus/` keep an earlier Llama Stack layout (`LlamaStackDistribution`, a separate vLLM `InferenceService`, Milvus, and an Atlassian MCP server). Those manifests use the `llamastack.io` API. Follow the numbered labs below.

## Administrator responsibilities

### Initial configuration

**Cluster administrators:**

- Set `ogx` and `mcplifecycleoperator` to `Managed` on the `DataScienceCluster`
- On a DataScienceCluster v2 object, set `llamastackoperator` to `Removed`
- Confirm Gen AI Studio is enabled on `OdhDashboardConfig` (`spec.dashboardConfig.genAiStudio`; the default is `true`)
- Create the `ogx` database on the Module 5 PostgreSQL instance
- Register MCP servers in `gen-ai-aa-mcp-servers`

**OpenShift AI users:**

- Deploy the `OGXServer` in the model project
- Enable tool calling on `qwen25-05b-llmd`
- Deploy the ticketing `MCPServer`
- Call `/v1/chat/completions` and `/v1/responses`, then repeat the agent turn in the playground

## Prerequisites

Complete Module 5 first. These objects must already exist:

| Kind | Name | Namespace |
| --- | --- | --- |
| LLMInferenceService | `qwen25-05b-llmd` | `project01-model-deploy` |
| Deployment | `postgres` | `maas-postgres` |
| DataScienceCluster | `default-dsc` | cluster |

### Platform requirements

* Red Hat OpenShift 4.22+
* Red Hat OpenShift AI 3.6
* OpenShift CLI (`oc`) and `jq` on your workstation
* Cluster administrator access, to patch the `DataScienceCluster` and the dashboard ConfigMap

`qwen25-05b-llmd` is the CPU build of Qwen2.5-0.5B-Instruct. Answers take longer than a GPU model, and a model this small sometimes answers in text without calling the tool. The labs check the runtime, the model registration, and the agent response separately.

> The required components assume that modules 1 and 5 have been completed, including the `qwen25-05b-llmd` deployment and the PostgreSQL instance in `maas-postgres`.

## Lab structure

This module has three hands-on sections:

1. **Enable OGX** — confirm `qwen25-05b-llmd` and its workload Service, turn on the OGX and MCP lifecycle components, and confirm Gen AI Studio
2. **Deploy an OGX server** — enable Hermes tool calling on the model, create the `ogx` database, deploy `OGXServer` `qwen-agents`, and send a chat completion through OGX
3. **Test an agent** — deploy the ticketing MCP server, register it for Gen AI Studio, run a Responses API turn, and review the same model and tool in the playground
