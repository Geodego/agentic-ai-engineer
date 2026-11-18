# Agent Memory

## Table of contents

- [1. Giving Agents a Sense of Continuity with Short-Term Memory](#1-giving-agents-a-sense-of-continuity-with-short-term-memory)
  - [1.1 Memory Is a Simulation](#11-memory-is-a-simulation)
  - [1.2 Ephemeral vs. Durable Memory](#12-ephemeral-vs-durable-memory)
  - [1.3 Short-Term vs. Long-Term Memory](#13-short-term-vs-long-term-memory)
  - [1.4 Strategies for Simulating Short-Term Memory](#14-strategies-for-simulating-short-term-memory)
  - [1.5 State vs. Session Memory](#15-state-vs-session-memory)
  - [1.6 Why Memory Matters](#16-why-memory-matters)
- [2. Agent Memory in LangGraph](#2-agent-memory-in-langgraph)
  - [2.1 Core Ideas](#21-core-ideas)
    - [2.1.1 Checkpointers (persistence)](#211-checkpointers-persistence)
    - [2.1.2 Threads (conversation containers)](#212-threads-conversation-containers)
    - [2.1.3 Config vs. State](#213-config-vs-state)
    - [2.1.4 `StateSnapshot` and time travel](#214-statesnapshot-and-time-travel)
  - [2.2 Code used in this lesson](#22-code-used-in-this-lesson)
    - [2.2.1 Define state and an update function](#221-define-state-and-an-update-function)
    - [2.2.2 Build a small workflow with a checkpointer and a thread](#222-build-a-small-workflow-with-a-checkpointer-and-a-thread)
    - [2.2.3 Config vs. State (clarity example)](#223-config-vs-state-clarity-example)
    - [2.2.4 Short-term memory with snapshots (time travel)](#224-short-term-memory-with-snapshots-time-travel)
  - [2.3 Tips](#23-tips)
  - [2.4 Summary](#24-summary)
  - [2.5 Most important to remember](#25-most-important-to-remember)

## 1. Giving Agents a Sense of Continuity with Short-Term Memory

LLMs are naturally stateless—they don’t remember past prompts or conversations unless that context is explicitly included. For agents to feel coherent and intelligent, they need a simulated form of memory that helps them maintain context throughout an interaction. This is where short-term memory comes into play.

### 1.1 Memory Is a Simulation

Agents don’t have real memory. What looks like memory is actually constructed by including previous interactions in the current prompt. This creates the illusion of continuity. The agent doesn’t remember; it’s simply reminded.

### 1.2 Ephemeral vs. Durable Memory

There are two main types of memory:

- **Ephemeral (In-application)**: Exists only during the session. Once the interaction ends, the memory disappears. This is useful for short-term context and is the focus of this discussion.
- **Durable (Persisted)**: Stored in databases or vector stores and available across sessions or days. This enables long-term memory but is not covered here.

### 1.3 Short-Term vs. Long-Term Memory

Short-term memory is like a live conversation—tracking what was just said and building on it. Long-term memory is broader, like remembering past conversations or facts shared across sessions. This module emphasizes short-term memory: maintaining context during a single thread of interaction.

### 1.4 Strategies for Simulating Short-Term Memory

1. **Full Conversation History**: Send all previous messages with each new input. Maintains full detail but consumes many tokens.
2. **Sliding Window**: Include only the most recent messages. Reduces token load but may lose earlier context.
3. **Summarization**: Condense earlier messages into a compact summary. Efficient but relies on effective summarization techniques.

Each method balances context preservation with efficiency. Larger prompts can exceed the model’s context window or lead to slower and costlier responses.

### 1.5 State vs. Session Memory

State refers to transient execution information—what the agent is doing right now. It disappears once the task ends.

Session memory covers the broader conversation, tracking tools used, decisions made, and prior responses across steps. While state helps with immediate logic, memory helps the agent act coherently over time.

### 1.6 Why Memory Matters

Short-term memory is what makes agents feel responsive and intelligent. It allows agents to:

- Understand ongoing conversations
- Track context across tool calls
- Reflect on earlier messages

Without memory, agents reset with every prompt. With memory, they feel like assistants capable of maintaining a meaningful dialogue.

## 2. Agent Memory in LangGraph

Persistent, context-aware agents need memory. LangGraph provides this through two pillars: checkpointers and threads. Config vs. state clarifies how runs are controlled and what data is remembered. State snapshots enable “time travel” to resume, branch, or debug at any saved moment. Short examples below show how to set up simple memory for conversations.

### 2.1 Core Ideas

#### 2.1.1 Checkpointers (persistence)

- Save snapshots of the agent’s full state after each step.
- Managed automatically when enabled; behave like save slots in a game.
- Enable recovery, inspection, and branching.

#### 2.1.2 Threads (conversation containers)

- Each conversation is isolated by a unique `thread_id`.
- Multiple conversations can run in parallel with separate memory.

#### 2.1.3 Config vs. State

- Config: runtime settings for execution (e.g., `thread_id`, `checkpoint_id`, user preferences). Treat as controls.
- State: evolving data the workflow processes (e.g., messages, counters). Treat as memory.

#### 2.1.4 `StateSnapshot` and time travel

- A snapshot captures full state at a specific moment.
- Resume from any checkpoint to debug, explore alternatives, or recover.
- Supports human-in-the-loop workflows.

### 2.2 Code used in this lesson

Use these snippets to practice building short-term memory with LangGraph.

#### 2.2.1 Define state and an update function

```python
from typing import TypedDict, List

class State(TypedDict):
    messages: List[str]

def add_message(state: State, message: str) -> State:
    return {"messages": state["messages"] + [message]}
```

#### 2.2.2 Build a small workflow with a checkpointer and a thread

```python
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint import InMemorySaver

# Build a workflow that appends a greeting
workflow = StateGraph(State)

def add_message_node(state: State) -> State:
    return add_message(state, "Hello!")

workflow.add_node("add_message", add_message_node)
workflow.add_edge(START, "add_message")
workflow.add_edge("add_message", END)

# Enable persistence
checkpointer = InMemorySaver()
graph = workflow.compile(checkpointer=checkpointer)

# Thread configuration isolates the conversation
config = {"configurable": {"thread_id": "user_123"}}

# Run the workflow with empty state
initial_state = {"messages": []}
result = graph.invoke(initial_state, config)
```

#### 2.2.3 Config vs. State (clarity example)

```python
# Config: controls the run
config = {
    "configurable": {
        "thread_id": "user_123",
        "checkpoint_id": "cp_001"
    }
}

# State: carries the actual data
state = {
    "messages": ["Hi, need help with an order."]
}
```

#### 2.2.4 Short-term memory with snapshots (time travel)

```python
# Save a message in the thread's state
state = {"messages": ["Order #12345"]}
config = {"configurable": {"thread_id": "user_123"}}
graph.invoke(state, config)

# Retrieve the latest snapshot for this thread
snapshot = graph.get_state(thread_id="user_123")

# Inspect the remembered messages
print(snapshot["messages"])  # Output: ['Order #12345']
```

### 2.3 Tips

- Use `thread_id` for isolation across users or conversations.
- Use `checkpoint_id` to reference or resume from specific saved moments when supported.
- Snapshots can be used to branch into alternate paths for exploration or correction.

### 2.4 Summary

- Memory in LangGraph comes from saved state across steps and runs.
- Checkpointers persist full state; threads isolate conversations via `thread_id`.
- Config controls execution; state holds evolving data.
- State snapshots enable time travel for debugging, branching, and recovery, supporting human-in-the-loop flows.

### 2.5 Most important to remember

- Use checkpointers plus `thread_id` to persist and isolate conversation memory.
- Treat config as execution controls and state as the agent’s memory; snapshots enable resuming or branching at saved moments.
