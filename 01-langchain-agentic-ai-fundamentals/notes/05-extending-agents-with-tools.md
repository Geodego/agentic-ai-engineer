# Extending Agents with Tools

## Table of contents

- [1. Extending Agents with Tools](#1-extending-agents-with-tools)
  - [1.1 Giving AI Agents the Power to Act with Tools](#11-giving-ai-agents-the-power-to-act-with-tools)
  - [1.2 Emerging Trends in Agentic AI](#12-emerging-trends-in-agentic-ai)
    - [1.2.1 Relative Usage as of 29 October 2026](#121-relative-usage-as-of-29-october-2026)
- [2. Functions as Tools in LangChain](#2-functions-as-tools-in-langchain)
  - [2.1 Encapsulating Functions as Tools](#21-encapsulating-functions-as-tools)
  - [2.2 Creating Tools with the `@tool` Decorator](#22-creating-tools-with-the-tool-decorator)
  - [2.3 Inspecting and Invoking Tools](#23-inspecting-and-invoking-tools)
  - [2.4 Binding Tools to a Model](#24-binding-tools-to-a-model)
  - [2.5 How the Model Decides When to Use a Tool](#25-how-the-model-decides-when-to-use-a-tool)
  - [2.6 Executing Tool Calls](#26-executing-tool-calls)
  - [2.7 Sending the Results Back to the Model](#27-sending-the-results-back-to-the-model)
  - [2.8 The Complete Flow](#28-the-complete-flow)
  - [2.9 Final Thoughts](#29-final-thoughts)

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

## 2. Functions as Tools in LangChain

### 2.1 Encapsulating Functions as Tools

A LangChain tool wraps a Python function together with a schema describing its name, purpose, and arguments. Once tools are bound to a chat model, the model can delegate specific tasks, such as precise calculations, to these functions during a conversation.

The model never runs a function itself; it only requests a call. Your application executes the tool and sends the result back to the model, as in the `get_weather` example in section 1.

### 2.2 Creating Tools with the `@tool` Decorator

Decorating a function with `@tool` turns it into a tool. LangChain infers the tool's name from the function name, its description from the docstring, and its argument schema from the type hints. Pass a string to the decorator to set the name explicitly.

```python
from langchain_core.tools import tool


@tool
def power(base: int, exponent: int) -> int:
    """Exponentiation: base a to the power e"""
    return base ** exponent


@tool("multiply")
def multiply(x: int, y: int) -> int:
    """Multiply two numbers together."""
    return x * y
```

The model reads the description when deciding whether to call a tool, so write it clearly.

### 2.3 Inspecting and Invoking Tools

A tool exposes the information the model will see:

```python
power.name         # 'power'
power.description  # 'Exponentiation: base a to the power e'
power.args         # {'base': {'title': 'Base', 'type': 'integer'}, 'exponent': {'title': 'Exponent', 'type': 'integer'}}
```

Call a tool directly with `invoke()`, passing its arguments as a dictionary:

```python
power.invoke({"base": 3, "exponent": 2})  # Returns: 9
```

### 2.4 Binding Tools to a Model

Collect the tools in a list, and build a map from tool name to tool so the application can look up whichever tool the model asks for:

```python
tools = [power, multiply]
tool_map = {tool.name: tool for tool in tools}
```

`bind_tools()` attaches the tools' schemas to the chat model, so the model knows it can call them:

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
llm_with_tools = llm.bind_tools(tools)
```

Binding only describes the tools to the model: their names, descriptions, and argument schemas. It does not make LangChain run them. Executing a requested tool stays in your code, as section 2.6 shows.

### 2.5 How the Model Decides When to Use a Tool

A conversation typically starts with a `SystemMessage` that sets the assistant's behavior and a `HumanMessage` containing the user's question:

```python
from langchain_core.messages import HumanMessage, SystemMessage

messages = [
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="What is 2 to the power 3?"),
]
response = llm_with_tools.invoke(messages)
```

Binding tools does not force the model to use them; it decides based on the question:

- **General questions**, such as "What is Udacity?" or "How are you?", get a direct text answer and no `tool_calls`.
- **Questions it can answer from training**, such as "What is 2 multiplied by 3?" when only `power` is bound, may also get a direct answer.
- **Questions that need external computation**, such as "What is 2 to the power 3?", return an `AIMessage` with empty `content` and a `tool_calls` list instead of an answer.

A tool-call response is therefore not the answer. The model has stopped to wait for the tool's result, which `response.response_metadata["finish_reason"]` confirms with the value `"tool_calls"` instead of `"stop"`. Answering such a question takes two model calls: the first decides which tool to call and with which arguments, and the second, made after your application has run the tool, turns the result into the reply.

### 2.6 Executing Tool Calls

Each entry in `tool_calls` gives the tool's name, its arguments, and a call ID:

```python
print(response.tool_calls)
```

```text
[{'name': 'power', 'args': {'base': 2, 'exponent': 3}, 'id': 'call_abc123', 'type': 'tool_call'}]
```

The model cannot run the tool itself: it only knows the schema sent by `bind_tools()`, not the Python function. Keeping execution in the application is also deliberate, because tools can have real effects, such as sending an email or writing to a database, and your code can validate, log, or refuse a call before running it.

The application must therefore execute each requested call: look up the tool by name, invoke it with the arguments, and wrap the result in a `ToolMessage` linked to the call's ID. The model can request several calls at once, so loop over all of them:

```python
from langchain_core.messages import ToolMessage

messages.append(response)  # the tool request must precede its results

for tool_call in response.tool_calls:
    tool = tool_map[tool_call["name"]]
    result = tool.invoke(tool_call["args"])
    messages.append(ToolMessage(content=str(result), tool_call_id=tool_call["id"]))
```

The `AIMessage` containing the tool calls must be added to `messages` before its `ToolMessage` results; otherwise, the model provider rejects the next request.

Two shortcuts are worth knowing:

- `tool.invoke(tool_call)`, passing the whole tool call, runs the tool and returns a ready-made `ToolMessage`.
- `parse_tool_calls(response.additional_kwargs["tool_calls"])`, from `langchain_core.output_parsers.openai_tools`, parses the raw provider output into the same structure as `response.tool_calls`, which is already parsed for you.

### 2.7 Sending the Results Back to the Model

Invoke the model again with the updated conversation. It now has the tool's output and turns it into a natural-language answer:

```python
final_response = llm_with_tools.invoke(messages)
print(final_response.content)  # For example: "2 to the power 3 is 8."
```

### 2.8 The Complete Flow

1. The user asks a question.
2. The model decides whether a tool is needed and, if so, returns `tool_calls`.
3. The application executes each requested tool.
4. The application sends the results back as `ToolMessage` objects.
5. The model produces the final answer.

After seeing a tool's result, the model may request another tool before it can answer. Applications therefore usually repeat steps 2–4 in a loop until a response contains no `tool_calls`:

```python
while True:
    response = llm_with_tools.invoke(messages)
    messages.append(response)

    if not response.tool_calls:  # no tool requested: this is the final answer
        break

    for tool_call in response.tool_calls:
        tool = tool_map[tool_call["name"]]
        messages.append(tool.invoke(tool_call))  # returns a ToolMessage

print(response.content)
```

This loop of calling the model, running the requested tools, and calling the model again is the core of an agent. LangChain's `create_agent` and LangGraph's `ToolNode` run it for you; writing it by hand, as in the [agents with tools demo](../demos/05-agents-with-tools.ipynb), shows what those helpers automate.

### 2.9 Final Thoughts

Encapsulating functions as tools lets LLMs interact with external systems, enabling more complex and dynamic AI applications. Tools make these interactions structured, reliable, and easy to extend, but the developer remains responsible for executing tools and managing the message flow. Combining LLM reasoning with external capabilities in this way is the foundation for building agentic systems.
