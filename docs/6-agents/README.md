# 🧠 Agents

## Introduction to agents on OpenShift AI

A model answers a prompt. An agent can also decide it needs a tool, call that tool, and finish the task with the result.

OpenShift AI 3.6 provides that path as a platform capability. **OGX** is the agent runtime (the successor to Llama Stack). **Gen AI Studio** is where you try a model and its tools before writing an application. The model stays the one you already published. In this course that model is `qwen25-05b-llmd` from Module 5.

## Key Capabilities

**Agent runtime** 🧠

OGX calls the model and, when the model asks, calls a tool. Applications and the Gen AI Studio playground use the same runtime.

**Responses API** 🔁

One request describes the task and the tools the model may use. OGX runs the tool, then returns the answer and a record of the tool call. Later turns can continue the same conversation.

**Shared models** 🔌

Agents use a model that is already deployed. This module uses the Models-as-a-Service model from Module 5.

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
- **Model serving** is `qwen25-05b-llmd` from Module 5
- **MCP server** publishes the tools the agent can call
- **Gen AI Studio** is where you try the model and the tools
- **PostgreSQL** stores the conversation
- **MLflow** stores saved prompts and registered skills
- **Gitea** stores the application request that the agent reads before it creates a Deployment

## Administrator Responsibilities

**Cluster administrators** enable OGX, the MCP lifecycle, and MLflow, confirm Gen AI Studio is available, and provide the PostgreSQL database. Later they keep those components current and troubleshoot connectivity between the runtime, the model, and the tools.

**OpenShift AI administrators** publish the shared model, register the tools projects may use, and check that an agent turn succeeds in Gen AI Studio. Later they add or remove tools and point agents at a different published model when one is ready.

## Prerequisites

* Red Hat OpenShift 4.22+
* Red Hat OpenShift AI 3.6
* OpenShift CLI (`oc`) and cluster administrator access
* Module 5 completed, including `qwen25-05b-llmd` and PostgreSQL

## Lab Structure

1. **Enable OGX** — Turn on the agent runtime and confirm Gen AI Studio
2. **Connect the shared model** — Attach `qwen25-05b-llmd` to OGX and confirm it answers in the Playground
3. **Complete an agent turn** — Add the OpenShift MCP server, list pods, create a Deployment, and change its CPU and memory in Gen AI Studio
4. **Install MLflow and the registries** — Deploy the shared MLflow server, save the agent instructions, register a skill, and save an agent that uses the model, that prompt, and that skill
5. **Gitea to OpenShift** — Deploy Gitea and its MCP server, then create a Deployment from a file stored in Gitea
