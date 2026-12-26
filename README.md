# Awesome AI Agent Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

Build and run AI agents. Choose components for a single task, combine them into a workflow and inspect what happened during a run.

⭐ **Found this list useful?** Star the repository to support its continued maintenance and easily find it again.

[![Sponsor](https://pricekit.link/github/cat/MKe4Ue.svg?text=Sponsor&color=b02968&motion=1)](https://pricekit.link/MKe4Ue)

## Find a tool

| I want to… | Browse |
| --- | --- |
| Build an agent with code | [Frameworks](#frameworks) |
| Remember information across sessions | [Memory](#memory) |
| Interact with websites | [Browser Agents](#browser-agents) |
| Test whether an agent completed a task | [Evaluation & Testing](#evaluation--testing) |
| Inspect agent runs and model costs | [Observability](#observability) |
| Coordinate multiple agents and long-running jobs | [Orchestration](#orchestration) |
| Run agent code and connect external services | [Infrastructure](#infrastructure) |
| Build an agent workflow visually | [Visual Platforms](#visual-platforms) |

Entries appear once, alphabetically within their main workflow. [How we select tools](CONTRIBUTING.md#selection-criteria) · [Suggest a tool](https://github.com/stackindex/awesome-ai-agent-tools/issues/new?template=suggest-a-tool.md)

## Frameworks

- [AI SDK](https://github.com/vercel/ai) - Builds TypeScript agents that call tools and stream responses from different model providers.
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) - Exposes Claude Code tools to Python applications with configurable permissions.
- [Google Agent Development Kit](https://github.com/google/adk-python) - Provides Python components for building, evaluating and deploying agents.
- [Haystack](https://github.com/deepset-ai/haystack) - Combines document retrieval, model calls and agent tools in modular pipelines.
- [LangChain](https://github.com/langchain-ai/langchain) - Connects chat models and tools through interchangeable components for building agents.
- [Mastra](https://github.com/mastra-ai/mastra) - Combines tool-using agents and step-by-step workflows in TypeScript.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Builds agents and coordinates multi-agent workflows in Python and .NET.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Defines Python agents with tools, handoffs to other agents and execution traces.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Validates structured agent outputs against Python types and Pydantic models.
- [smolagents](https://github.com/huggingface/smolagents) - Lets an agent write Python code to call tools and combine their results.
- [Strands Agents](https://github.com/strands-agents/harness-sdk) - Gives Python and TypeScript developers control over the agent loop and its tools.

## Memory

- [Cognee](https://github.com/topoteretes/cognee) - Turns documents and conversations into searchable graphs for long-term agent memory.
- [Graphiti](https://github.com/getzep/graphiti) - Tracks how facts and relationships change over time in a queryable graph.
- [Hindsight](https://github.com/hindsightai/hindsight) - Stores agent experiences and retrieves relevant observations for later tasks.
- [LangMem](https://github.com/langchain-ai/langmem) - Extracts facts from conversations and uses feedback to refine agent prompts.
- [Letta](https://github.com/letta-ai/letta) - Keeps agent state and editable memory across conversations.
- [Mem0](https://github.com/mem0ai/mem0) - Extracts and retrieves user preferences from past interactions to personalize replies.
- [Memory Cloud](https://github.com/DomiAi2026/memory-cloud) - Shares one cloud memory across Claude Code, Codex, Cursor and other Agents, where the standalone MCP server saves the memories written through its tools, while the full connector can upload session transcripts and the service does not automatically redact secrets.
- [Supermemory](https://github.com/supermemoryai/supermemory) - Indexes documents and conversations so agents can retrieve context through an API.

## Browser Agents

- [Browser Use](https://github.com/browser-use/browser-use) - Runs an agent that translates a task into Python actions in a browser.
- [Nanobrowser](https://github.com/nanobrowser/nanobrowser) - Runs browser tasks in separate tab groups using a local model or a hosted provider.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Lets agents inspect page structure and interact with browser controls through MCP.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) - Uses visual cues and language models to automate browser workflows such as filling forms.
- [Stagehand](https://github.com/browserbase/stagehand) - Combines scripted browser actions with natural-language instructions and structured data extraction.

## Evaluation & Testing

- [AgentEvals](https://github.com/langchain-ai/agentevals) - Checks the sequence of tools an agent called against a reference or a model-based judge.
- [Braintrust SDK](https://github.com/braintrustdata/braintrust-sdk-javascript) - Runs JavaScript evaluation experiments and captures traces for individual test cases.
- [DeepEval](https://github.com/confident-ai/deepeval) - Turns expected agent behavior into automated Python tests with configurable metrics.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - Builds evaluation tasks with multi-turn dialogue, tool use and model-based grading.
- [OpenAI Evals](https://github.com/openai/evals) - Runs benchmark tasks from a shared registry and supports custom evaluation templates.
- [Ragas](https://github.com/vibrantlabsai/ragas) - Scores retrieval quality and how well generated answers match the evidence provided.

## Observability

- [AgentOps](https://github.com/AgentOps-AI/agentops) - Monitors Python agent sessions and tracks model usage and cost.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Collects OpenTelemetry traces to investigate model calls and retrieval steps.
- [Langfuse](https://github.com/langfuse/langfuse) - Links model calls and retrieval traces to prompt versions and evaluation scores.
- [OpenLIT](https://github.com/openlit/openlit) - Shows tool calls, model requests and their costs in OpenTelemetry traces.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - Adds OpenTelemetry instrumentation to model clients and agent frameworks.
- [Weave](https://github.com/wandb/weave) - Groups traces into conversations and turns so developers can inspect each tool call.
- [NeoMundi Integrations](https://github.com/neomundi-io/neomundi-integrations) - Provides connectors and examples for measuring AI agent and workflow outputs, with measurement records available for later review.

## Orchestration

- [Agno](https://github.com/agno-agi/agno) - Combines agents into teams and deploys them as services through AgentOS.
- [BeeAI Framework](https://github.com/i-am-bee/beeai-framework) - Coordinates agents and tools in Python or TypeScript workflows.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Assigns roles and tasks to a team of agents and coordinates their work.
- [Inngest](https://github.com/inngest/inngest) - Runs background workflows as steps that can retry independently after failures.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Models an agent workflow as a graph that can pause, persist state and resume.
- [Temporal Python SDK](https://github.com/temporalio/sdk-python) - Runs long-lived Python workflows that can resume after worker interruptions.

## Infrastructure

- [ai-panel](https://github.com/ai-dashboad/ai-panel) - Self-hosted AI API gateway that lets coding agents and SDKs call upstream models through OpenAI- or Anthropic-compatible endpoints, with key-pool failover and usage limits.
- [Composio](https://github.com/composiohq/composio) - Manages user connections and exposes actions from external apps as agent tools.
- [E2B](https://github.com/e2b-dev/e2b) - Runs code generated by agents in isolated cloud sandboxes.
- [Lazyform](https://lazyform.dev/docs/mcp) - Exposes form creation and submission retrieval as MCP tools for coding agents.
- [LiteLLM](https://github.com/BerriAI/litellm) - Routes requests across model providers and tracks spending through a common API.
- [Magic Hour MCP](https://magichour.ai/mcp) - Exposes video, image, and audio generation and editing tools to AI agents via a hosted Streamable HTTP MCP server.
- [Modal SDK](https://github.com/modal-labs/modal-client) - Starts cloud sandboxes and invokes deployed functions from application code.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Creates and manages isolated execution environments for agent tasks.
- [Portkey AI Gateway](https://github.com/Portkey-AI/gateway) - Routes model requests across providers with configurable retries and fallbacks.
- [SocialMCP](https://getsocialmcp.com/) - Gives agents an MCP server, CLI and REST API for managing a social publishing calendar.

## Visual Platforms

- [Dify](https://github.com/langgenius/dify) - Connects knowledge retrieval, model calls and tools on a visual workflow canvas.
- [Langflow](https://github.com/langflow-ai/langflow) - Builds agent workflows visually and exposes them as tools through an MCP server.
- [n8n](https://github.com/n8n-io/n8n) - Combines AI agent steps, application integrations and custom code in automated workflows.
- [Sim](https://github.com/simstudioai/sim) - Turns application events into background agent runs with integrated execution logs.

## Contributing

[StackIndex](https://github.com/stackindex) welcomes corrections and new tools. Check the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. We review official sources and check links weekly. Inclusion does not imply hands-on testing or endorsement.

## License

[CC0 1.0](LICENSE)
