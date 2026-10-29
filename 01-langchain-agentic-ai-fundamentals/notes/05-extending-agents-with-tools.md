# Extending Agents with Tools

## Table of contents

- [1. Extending Agents with Tools](#1-extending-agents-with-tools)
  - [1.1 Giving AI Agents the Power to Act with Tools](#11-giving-ai-agents-the-power-to-act-with-tools)
  - [1.2 Emerging Trends in Agentic AI](#12-emerging-trends-in-agentic-ai)
    - [1.2.1 Relative Usage as of 29 October 2026](#121-relative-usage-as-of-29-october-2026)

## 1. Extending Agents with Tools

How a tool call works: the model requests a call to `get_weather`. Your application runs the function and sends the result back to the model, as the diagram in the video shows.

### 1.1 Giving AI Agents the Power to Act with Tools

Language models are strong at reasoning, but without tools, they can only talk—not act. Tools extend an agent’s capabilities beyond text, allowing it to interact with real-world systems like APIs, databases, and mathematical engines.

Tools function like a utility belt for agents. Without access to tools, an agent can't check real-time data like the weather, do precise calculations, or retrieve company records. It might guess or hallucinate. With tools, agents can reliably perform tasks and fetch accurate, up-to-date information.

Common types of tools include:

- Web search APIs to answer real-time questions
- Math functions to ensure precision in calculations
- APIs and webhooks to access services like Slack, CRMs, or travel systems
- Databases (SQL/NoSQL) to store or retrieve structured data
- Code execution (e.g., Python) for transformations, automation, or logic

Early tool integrations used prompt-based cues like “Calling calculator with X and Y,” followed by backend parsing. This approach was fragile and easy to break. A more reliable method is Function Calling, where tools are formally defined and models are trained to use them correctly.

To enable Function Calling, two components are needed:

1. A model trained to recognize tool-use situations, fill in arguments, and format calls in structured JSON.
2. An API that can detect and handle tool calls, returning the result to the model.

For example, when a user asks, “What’s the weather in São Paulo?”, the model sends a `tool_call` to `get_weather(city="Sao Paulo")`. The backend retrieves the data, returns the result, and the model incorporates it into a natural reply.

More advanced developments are emerging. OpenAI’s Operator, Anthropic’s Model Context Protocol (MCP), and Google’s Agent-to-Agent (A2A) initiative aim to standardize how tools are accessed and how agents communicate across systems. These trends point toward a future of collaborative, multi-agent systems where each agent specializes in a task.

In summary:

- Tools turn agents from passive responders into active problem-solvers.
- Function Calling connects language models to actions.
- Standardized protocols are paving the way for coordinated, multi-agent systems.

![Agent tools: web search APIs, math functions, APIs and webhooks, databases, and agents](assets/05-extending-agents-with-tools/agent-tools.png)

### 1.2 Emerging Trends in Agentic AI

![Emerging trends in agentic AI: OpenAI's Operator Computer-Using Agent (CUA), Anthropic's Model Context Protocol (MCP), and Google's Agent2Agent Protocol (A2A)](assets/05-extending-agents-with-tools/emerging-trends-in-agentic-ai.png)

- **OpenAI's Operator and its Computer-Using Agent (CUA):** An agent that operates a web browser the way a person does, reading screenshots and using the mouse and keyboard to complete tasks.
- **Anthropic's Model Context Protocol (MCP):** An open protocol that standardizes how applications expose tools, data, and prompts to LLMs, so one tool server works with any MCP-compatible client.
- **Google's Agent2Agent Protocol (A2A):** An open protocol that lets agents built with different vendors and frameworks discover each other's capabilities and exchange tasks and messages.

#### 1.2.1 Relative Usage as of 29 October 2026

No single metric covers all three. MCP and A2A are open protocols with public SDKs, so weekly package downloads give a comparable signal. CUA was a model and product rather than a protocol, so it has no equivalent figure.

| | Weekly SDK downloads (npm + PyPI) | Status |
| --- | --- | --- |
| **MCP** | ~157.7M (86.8M `@modelcontextprotocol/sdk` + 70.9M `mcp`) | Most widely used; hosted by the Linux Foundation's Agentic AI Foundation (AAIF) since December 2025 |
| **A2A** | ~8.6M (5.7M `@a2a-js/sdk` + 2.9M `a2a-sdk`) | v1.0 released March 2026; 150+ supporting organizations; joined the AAIF in August 2026 |
| **CUA** | Not applicable | Standalone Operator folded into ChatGPT agent in July 2025; the `computer-use-preview` API model was shut down on 23 July 2026 |

- **MCP** has roughly 18 times A2A's SDK downloads and is the de facto standard for connecting agents to tools and data.
- **A2A** is much smaller but has platform backing: Microsoft integrates it in Azure AI Foundry and Copilot Studio, and AWS in Amazon Bedrock AgentCore Runtime.
- **CUA** is no longer a separate offering. OpenAI lists `gpt-5.6-terra` as the replacement for `computer-use-preview`.

MCP and A2A are complementary rather than competing: MCP connects an agent to tools, while A2A connects agents to each other. Download counts include CI and dependency installs, so they measure ecosystem reach, not the number of distinct users.

Sources: [npm downloads API](https://api.npmjs.org/downloads/point/last-week/@modelcontextprotocol/sdk) (week of 22–28 October 2026), [pypistats](https://pypistats.org/packages/mcp) (last 7 days), [OpenAI API deprecations](https://developers.openai.com/api/docs/deprecations), [A2A first-year announcement](https://www.prnewswire.com/news-releases/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year-302737641.html) (9 April 2026), [Forbes on A2A joining the AAIF](https://www.forbes.com/sites/janakirammsv/2026/08/19/agent2agent-joins-the-agentic-ai-foundation-alongside-mcp/), [Introducing Operator](https://openai.com/blog/introducing-operator).
