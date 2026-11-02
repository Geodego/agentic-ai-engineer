# Agent State

## Table of contents

- [1. Managing Agent State with State Machines](#1-managing-agent-state-with-state-machines)
  - [1.1 Stateless vs. Stateful Systems](#11-stateless-vs-stateful-systems)
  - [1.2 What Is Agent State?](#12-what-is-agent-state)
  - [1.3 Using State Machines to Manage Execution](#13-using-state-machines-to-manage-execution)
  - [1.4 The Execution Loop](#14-the-execution-loop)
  - [1.5 Defining the State Schema](#15-defining-the-state-schema)
  - [1.6 Conditional Transitions](#16-conditional-transitions)
  - [1.7 Summary](#17-summary)
- [2. Agent State Management in LangGraph](#2-agent-state-management-in-langgraph)
  - [2.1 Code and Examples](#21-code-and-examples)
  - [2.2 TypedDict vs Pydantic (when to choose what)](#22-typeddict-vs-pydantic-when-to-choose-what)
  - [2.3 Concepts to Remember](#23-concepts-to-remember)
  - [2.4 Recap](#24-recap)
  - [2.5 Takeaways](#25-takeaways)

## 1. Managing Agent State with State Machines

LLMs are stateless by default—each interaction is isolated, with no memory of prior prompts. But intelligent agents often need context to manage complex tasks. This requires state: a representation of what the agent knows and is doing during a task.

### 1.1 Stateless vs. Stateful Systems

In a stateless system, every prompt is treated independently. LLMs work this way unless given context in the input. In contrast, a stateful system tracks what has already happened, like the items in an online shopping cart. This ability to retain context is essential for agents that take multiple steps or interact with tools across time.

### 1.2 What Is Agent State?

For LLM-based agents, the state includes:

- The original user input
- System instructions
- A message history
- Any tool calls made or pending
- Intermediate results from prior steps

This state is ephemeral—it only exists while the task is running, unless explicitly saved. It functions like working memory, tracking progress and context throughout the execution.

### 1.3 Using State Machines to Manage Execution

Agents can be modeled as state machines. A state machine transitions through defined steps, updating the internal state at each one. For example, steps may include:

- Preparing the prompt
- Calling the LLM
- Checking for tool use
- Executing tools
- Deciding what to do next

Each step receives the current state, processes it, and returns an updated version. Transitions between steps depend on the contents of the state—this makes the workflow conditional and adaptable.

### 1.4 The Execution Loop

The agent's process typically follows a loop:

1. Receive user query → start with an empty state
2. Step 1: Prepare system and user messages
3. Step 2: Run LLM to generate a response
4. Step 3: If tools are requested:
   - Execute tools
   - Update the state with results
   - Repeat step 2
5. If no tools are needed → end the task

This loop builds a structured execution flow, where the agent reasons, acts, and refines its output through multiple steps.

### 1.5 Defining the State Schema

A type system like Python’s `TypedDict` can define the agent's state structure. Fields might include:

- `query`: the user input
- `instructions`: system guidance
- `messages`: chat history
- `tool_calls`: pending or completed tool interactions

Each function in the agent’s logic receives and returns an object matching this schema, ensuring consistency across steps.

### 1.6 Conditional Transitions

Transitions between steps are dynamic. For instance, the agent should only move to a tool execution step if tools were selected. Transition functions examine the current state and decide which step to take next, often updating the state along the way.

### 1.7 Summary

- LLMs are stateless, but agents require state to handle complex workflows
- A state machine offers a modular way to manage that state
- The state includes the agent’s instructions, messages, tool use, and intermediate results
- Execution state is temporary, like working memory, and is cleared when the task ends
- Structuring agents as state machines makes them more predictable, testable, and reliable

## 2. Agent State Management in LangGraph

LangGraph uses a structured state to keep agent data consistent as it moves through a workflow. For a customer service agent, this state can include conversation history, user preferences, routing decisions (department), and pending tasks. As nodes process information, the state is updated and passed along, enabling modular and maintainable agent behavior.

Two schema options define this state:

- `TypedDict` for speed and simplicity with Python-native types.
- `Pydantic` for runtime validation and richer models, useful when strict data integrity is required.

State updates are controlled with reducers. By default, updates overwrite values, but reducers allow custom behavior such as append for lists. Each field in the state acts as a separate channel, so nodes can read and write specific pieces independently (e.g., only `messages` or only `department`). LangGraph also supports advanced patterns such as command objects for complex updates, conditional edges for routing based on state, and persistence/checkpointing for pausing, resuming, or time travel debugging.

### 2.1 Code and Examples

`TypedDict` example for an agent’s state:

```python
from typing import TypedDict

class AgentState(TypedDict):
    messages: list[str]
    user_preferences: dict
    department: str
    pending_tasks: list[str]
```

Reducer example to append messages instead of overwriting:

```python
from typing import Annotated, TypedDict
from operator import add

class State(TypedDict):
    messages: Annotated[list[str], add]  # Append new messages
    department: str                      # Overwrite by default
```

Notes:

- Without a reducer, updates overwrite the existing value.
- With `Annotated` and `operator.add`, list updates append to the existing list.

`add_messages` vs `operator.add` for chat messages:

```python
from typing import Annotated, TypedDict
from operator import add
from langchain_core.messages import AnyMessage
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]  # chat history
    issue_history: Annotated[list[str], add]             # plain list
```

`operator.add` only concatenates two lists. `add_messages` is LangGraph's message-aware reducer:

- Merges by message ID: messages without an ID get one, and an update whose ID already exists replaces that message instead of adding a duplicate.
- Deletes messages: returning `RemoveMessage(id=...)` removes a message, for example to trim history. `operator.add` can only grow the list.
- Accepts flexible input: `("user", "hi")`, `{"role": "user", "content": "hi"}`, or a single message not wrapped in a list are converted to message objects. `operator.add` raises a `TypeError` on anything but a list.

This matters with a checkpointer. If a caller passes the saved history plus a new message (`current_state["messages"] + [HumanMessage(...)]`), `add_messages` recognises the existing IDs and only appends the new message, while `operator.add` would duplicate the whole history on every turn.

Rule of thumb: use `operator.add` for simple lists such as `issue_history`, and `add_messages` for chat messages. `MessagesState` is a ready-made state whose `messages` field already uses `add_messages`.

### 2.2 TypedDict vs Pydantic (when to choose what)

- `TypedDict`
  - Lightweight and Python-native
  - High performance, no runtime validation
  - Simple dictionary-like access
  - Good for prototyping and performance-sensitive flows
- `Pydantic`
  - Runtime validation for data integrity
  - Supports complex structures and methods
  - Better for production scenarios requiring strict validation
  - Moderate performance due to validation overhead

### 2.3 Concepts to Remember

- `MessagesState`
  - A built-in state shape for maintaining conversation history in chat-oriented agents.
- State channels
  - Each field (`messages`, `department`, `pending_tasks`, etc.) acts as an independent channel.
  - Nodes can read/write to specific channels, enabling modular workflows.
- Reducers
  - Define how updates are applied per channel.
  - Common patterns: overwrite (default), append for lists, or custom logic.
- Immutable state
  - State is not changed in place: nodes return a dict containing only the fields they update (a partial update).
  - LangGraph merges that update into the current state, applying each field's reducer.

    ```python
    # Wrong: mutates the state passed in
    def route(state: State):
        state["department"] = "billing"
        return state

    # Right: returns only the fields to update
    def route(state: State):
        return {"department": "billing"}
    ```

- `InMemorySaver` (checkpointer)
  - A checkpointer saves the graph's state after every step, so a later `invoke()` on the same thread continues from the saved state instead of starting empty.
  - Attach it when compiling and identify the conversation with a `thread_id` in the config; each `thread_id` has its own separate state.
  - `InMemorySaver` keeps checkpoints in memory only, so they are lost when the process stops: fine for demos and tests, while production uses a persistent checkpointer such as `SqliteSaver` or `PostgresSaver`.

    ```python
    from langgraph.checkpoint.memory import InMemorySaver

    app = workflow.compile(checkpointer=InMemorySaver())
    config = {"configurable": {"thread_id": "user123"}}

    app.invoke({"messages": [HumanMessage(content="My bill is too high")]}, config=config)
    # Same thread_id: the saved state is loaded, only the new message is added
    app.invoke({"messages": [HumanMessage(content="My internet is not working")]}, config=config)

    app.get_state(config).values  # inspect the saved state
    ```

- Advanced features
  - Command objects for complex, consistent state mutations.
  - Conditional edges to route flow based on current state (e.g., route to billing when the request is about billing).
  - Persistence and checkpointing to save state at each step for pause, resume, and time travel.

### 2.4 Recap

Clear state design enables robust agent behavior in LangGraph. Choose between `TypedDict` and `Pydantic` based on speed versus validation needs. Use channels and reducers to control how each piece of state evolves as the graph runs. Advanced tools like command objects, conditional edges, and checkpointing support reliable, production-ready workflows.

### 2.5 Takeaways

- Choose the state schema to match constraints: `TypedDict` for speed and simplicity; `Pydantic` for safety and validation.
- Use reducers and channels to make updates predictable and modular, especially for conversation history and routing.
