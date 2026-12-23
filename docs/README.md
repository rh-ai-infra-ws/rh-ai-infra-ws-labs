# Red Hat Openshift AI Infrastructure Workshop 🚀

 👋 Welcome to the Openshift AI Infrastructure Workshop! 👋

This workshop will provide a comprehensive review of the key aspects of OpenShift AI, focusing on the infrastructure topics essential for successful deployment. It is designed to help infrastructure engineers, platform engineers, data scientists, and other team members understand the underlying infrastructure components of the OpenShift AI solution. Crucially, the content will ensure participants can properly configure the solution for scaling in a production environment serving a large number of final clients.

##  🤖  Module 1 - [ Operator & Components](1-ocp-ai-operator-components/README.md)

The **Operator & Components with OpenShift AI** module serves as the foundational entry point for this workshop. IT details the complete deployment lifecycle—from the initial Operator subscription via the Operator Lifecycle Manager (OLM) to the precise configuration of DataScienceCluster (DSC) and DSCInitialization (DSCI) custom resources. Participants will learn how to architect the control plane, manage component states (Managed, Removed, or Unmanaged).

##  🏎️  Module 2 - [ Accelerators Integration](2-accelerators-integration/README.md)

The **Accelerators Integration with Openshift AI module** is a core part of the OpenShift AI Infrastructure Workshop that focuses on managing, integrating, and optimizing specialized hardware to accelerate AI/ML workloads like NLP and deep learning. Building on the foundational concepts of hardware enablement, the course details how organizations can transition from basic GPU provisioning to a highly optimized GPU-as-a-Service (GPUaaS) architecture.

##  🎢  Module 3 - [ Distributed Inference](3-distributed-inference/README.md)

**Production Inference with Openshift AI** is a half day module focused on achieving scalable and high-performance inference. The curriculum is structured around four main topics: Fundamentals of Model Serving, Serving GenAI and Predictive models, LLMs Distributed Inference, and Benchmark. The foundational section introduces Red Hat OpenShift AI (RHOAI) as a comprehensive model serving platform that leverages KServe to simplify deploying and managing AI models by handling infrastructure, autoscaling, monitoring, and lifecycle management for production-ready environments. This transformation turns static model artifacts into live, accessible endpoints that applications can use to generate predictions or other content.

##  🏋️  Module 4 - [ Distributed Training](4-distributed-training/README.md)

**Distributed Training with OpenShift AI** covers scaling model training across multiple nodes and GPUs. Participants enable distributed-workloads components in the DataScienceCluster, explore different templates for creating jobs and managing cluster resources, and run a hands-on distributed training tasks with Kueue-backed resource admission.

##  🔐  Module 5 - [ Models-as-a-Service](5-models-as-a-service/README.md)

**Models-as-a-Service (MaaS) with OpenShift AI** This module covers deploying and managing OpenShift AI Models as a Service, from initial configuration through to monitoring. Participants will learn how to configure the gateway infrastructure, deploy models with MaaS governance, create and manage subscriptions with token limits, implement authorization policies for API gateway access, manage API keys for programmatic access, and enable observability for cost attribution and usage tracking. The hands-on labs demonstrate how MaaS acts as a governance layer that enforces centralized policies, provides self-service API key management, and enables usage monitoring.

##  🧠  Module 6 - [ Agents](6-agents/README.md)

**Agents with OGX** covers the OpenShift AI 3.6 agent runtime. Participants enable the OGX and MCP lifecycle components, deploy an `OGXServer` that calls the `qwen25-05b-llmd` model from Module 5, and check that model in the Playground. They then use the MCP server for Red Hat OpenShift from Gen AI Studio to list pods, create a Deployment, and change its CPU and memory. They install MLflow, use it as the prompt registry and the skills registry, and save an agent that uses the model, the prompt, and a skill. They then deploy Gitea and create an OpenShift Deployment from a file the agent reads through the Gitea MCP server.