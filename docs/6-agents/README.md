# 🧠 Agents

## Introduction to agents on OpenShift AI

A model answers a prompt. An agent can also decide it needs a tool, call that tool, and finish the task with the result.

OpenShift AI 3.6 provides that path as a platform capability. **OGX** is the agent runtime (the successor to Llama Stack). **Gen AI Studio** is where you try a model and its tools before writing an application. The models stay the ones you already published in Module 5: `qwen25-05b-llmd`, served in the cluster, and `gpt-oss-120b`, the external model from lab 5.6.

## Key Capabilities

**Agent runtime** 🧠

OGX calls the model and, when the model asks, calls a tool. Applications and the Gen AI Studio playground use the same runtime.

**Responses API** 🔁

One request describes the task and the tools the model may use. OGX runs the tool, then returns the answer and a record of the tool call. Later turns can continue the same conversation.

**Shared models** 🔌

Agents use a model that is already deployed. OGX sends each model call through the Gen AI Studio backend, which resolves the model to its endpoint and credentials. One server can therefore offer `qwen25-05b-llmd` and `gpt-oss-120b`.

**Tools through MCP** 🛠️

Model Context Protocol (MCP) is how a tool is offered to an agent. The lab uses the MCP server for Red Hat OpenShift so the agent can list pods and change a Deployment.

**Gen AI Studio** 🧪

Gen AI Studio is generally available in OpenShift AI 3.6. You use the playground to talk to the model, see which models and tools the project can use, and try an agent turn.

**Conversation state** 🗄️

OGX stores conversations in PostgreSQL. This module reuses the database from Module 5.

## When to Use an Agent

| **Use an agent** | **Call the model directly** |
| --- | --- |
| The task needs a tool or more than one step | A single answer is enough |
| The platform should keep the conversation | The client keeps its own history |
| You want to try the model and its tools in Gen AI Studio first | You only need a chat completion |

## Architecture Overview

- **OGX** runs the agent turn: model, tools, and conversation
- **Models** are `qwen25-05b-llmd` and `gpt-oss-120b` from Module 5, reached through the MaaS gateway
- **MCP server** publishes the tools the agent can call
- **Gen AI Studio** is where you try the model and the tools
- **PostgreSQL** stores the conversation
- **MLflow** stores saved prompts and registered skills
- **Gitea** stores the application request that the agent reads before it creates a Deployment

## Choosing a model

| Model | Where it runs | Use it for |
| --- | --- | --- |
| `qwen25-05b-llmd` | In the cluster, on CPU | Chat and single tool calls with one argument, such as listing pods |
| `gpt-oss-120b` | External endpoint behind Models-as-a-Service (lab 5.6) | Tool calls that write a whole object, such as creating or changing a Deployment, and the two-step Gitea workflow |

Qwen2.5-0.5B is small enough for CPU, but it often skips the tool call or writes a Deployment the API rejects. The labs name the model to select at each step.

## Administrator Responsibilities

**Cluster administrators** enable OGX, the MCP lifecycle, and MLflow, confirm Gen AI Studio is available, and provide the PostgreSQL database. Later they keep those components current and troubleshoot connectivity between the runtime, the model, and the tools.

**OpenShift AI administrators** publish the shared model, register the tools projects may use, and check that an agent turn succeeds in Gen AI Studio. Later they add or remove tools and point agents at a different published model when one is ready.

## Prerequisites

* Red Hat OpenShift 4.22+
* Red Hat OpenShift AI 3.6
* OpenShift CLI (`oc`) and cluster administrator access
* Module 5 completed, including `qwen25-05b-llmd`, PostgreSQL, and the MaaS gateway with both HTTPS listeners from lab 5.1
* Lab 5.6 completed, so `gpt-oss-120b` and the subscription `gpt-oss-120b-demo` exist. Recommended: without it, the steps that create a Deployment rarely succeed

## Lab Structure

1. **Enable OGX** — Turn on the agent runtime and confirm Gen AI Studio
2. **Connect the shared models** — Deploy an OGX server that reaches `qwen25-05b-llmd` and `gpt-oss-120b` through the Gen AI Studio backend, and confirm both answer in the Playground
3. **Complete an agent turn** — Add the OpenShift MCP server, list pods, create a Deployment, and change its CPU and memory in Gen AI Studio
4. **Install MLflow and the registries** — Deploy the shared MLflow server, save the agent instructions, register a skill, and save an agent that uses the model, that prompt, and that skill
5. **Gitea to OpenShift** — Deploy Gitea and its MCP server, then create a Deployment from a file stored in Gitea
