# Agentic Workflows with LangGraph

## Table of contents

- [1. Introduction to Agents with LangGraph](#1-introduction-to-agents-with-langgraph)
  - [1.1 Chains vs. Agents](#11-chains-vs-agents)
  - [1.2 Why LangGraph?](#12-why-langgraph)
  - [1.3 Graphs in LangGraph](#13-graphs-in-langgraph)
  - [1.4 Graph-Based AI Workflows](#14-graph-based-ai-workflows)
  - [1.5 Integration with LangChain](#15-integration-with-langchain)
  - [1.6 Final Thoughts](#16-final-thoughts)
- [2. Agentic Workflows with LangGraph](#2-agentic-workflows-with-langgraph)
  - [2.1 Setting Up the Workflow](#21-setting-up-the-workflow)
  - [2.2 Executing and Visualizing](#22-executing-and-visualizing)
  - [2.3 Final Thoughts](#23-final-thoughts)
- [3. Simple Workflows with LangGraph](#3-simple-workflows-with-langgraph)
  - [3.1 Overview](#31-overview)
  - [3.2 Basic Data Processing Workflow](#32-basic-data-processing-workflow)
    - [3.2.1 State Definition](#321-state-definition)
    - [3.2.2 Node A](#322-node-a)
    - [3.2.3 Node B](#323-node-b)
    - [3.2.4 Workflow Construction](#324-workflow-construction)
    - [3.2.5 Execution Example](#325-execution-example)
  - [3.3 LLM-Based Workflow](#33-llm-based-workflow)
    - [3.3.1 State Definition](#331-state-definition)
    - [3.3.2 LLM Node](#332-llm-node)
    - [3.3.3 Workflow Construction](#333-workflow-construction)
    - [3.3.4 Execution Example](#334-execution-example)
  - [3.4 Key Concepts Highlighted](#34-key-concepts-highlighted)
  - [3.5 Conclusion](#35-conclusion)
- [4. Routing Functions and Conditional Edges](#4-routing-functions-and-conditional-edges)
  - [4.1 What a Routing Function Does](#41-what-a-routing-function-does)
  - [4.2 Choosing source, path, and path_map](#42-choosing-source-path-and-path_map)
  - [4.3 Returning Node Names or Action Labels](#43-returning-node-names-or-action-labels)
    - [4.3.1 Return Node Names Directly](#431-return-node-names-directly)
    - [4.3.2 Return Action Labels and Map Them to Nodes](#432-return-action-labels-and-map-them-to-nodes)
  - [4.4 Complete Router Example](#44-complete-router-example)
  - [4.5 State Before and After Routing](#45-state-before-and-after-routing)
  - [4.6 Invalid Actions and Common Mistakes](#46-invalid-actions-and-common-mistakes)

## 1. Introduction to Agents with LangGraph

Simple LLM calls are limited by the knowledge the model was trained on. To overcome this, developers use Chains or Agentic Systems to give LLMs more control over application workflows.

### 1.1 Chains vs. Agents

- **Chains:** Define fixed steps before and after an LLM call, ensuring reliable execution. The same set of steps runs on every call.
- **Agents:** Allow the LLM to decide the flow of execution dynamically. For example, the LLM can:
  - pick one of two possible paths;
  - call one of the many tools available;
  - judge whether a generated answer needs more work before returning it.

### 1.2 Why LangGraph?

Giving more control to an LLM reduces reliability—but LangGraph helps maintain reliability while enabling agentic behavior. In general, the more control an LLM has over an application, the less its reliability can be guaranteed; LangGraph shifts that curve, preserving higher reliability as the agent gains control.

LangGraph is an open-source framework. Unlike many other agent frameworks, it does not hide complex prompts that are hard to debug, so you always stay in control:

- More flexibility in designing workflows.
- Clear visibility into control flow (no hidden complex prompts).
- Supports cycles and persistence, making it suitable for iterative AI workflows.

### 1.3 Graphs in LangGraph

LangGraph structures workflows as graphs with nodes and edges:

- **Nodes:** Python functions that define agent logic.
- **Edges:** Python functions that decide which node runs next based on state.

If you have used NetworkX, Python's graph library, the API will look familiar: LangGraph was inspired by it.

### 1.4 Graph-Based AI Workflows

Graphs are widely used in AI and data-driven applications:

- **Social Networks:** Users (nodes) connected by relationships (edges).
- **E-Commerce:** Items and customers as nodes, with purchasing behavior forming edges. Sites like Amazon can model recommendation engines this way: a few hops through the graph produce the "Customers who viewed this item also bought…" feature.

In LangGraph, this concept is applied to AI workflows, where decision-making paths are dynamically determined.

### 1.5 Integration with LangChain

LangGraph works independently, but it integrates seamlessly with LangChain, allowing developers to:

- Use LangChain components to build nodes and edges.
- Leverage LangGraph for workflow orchestration.

LangChain is not required: nodes can be plain Python functions that LangGraph orchestrates. Using both, as this lesson does, speeds up development.

### 1.6 Final Thoughts

LangGraph enables structured, agent-driven AI applications while keeping control and reliability in the hands of developers. By combining LangChain and LangGraph, it’s possible to build dynamic, intelligent applications that adapt to user inputs and external data.

## 2. Agentic Workflows with LangGraph

Agentic workflows allow LLMs to control execution flow, adapting to user input, conditions, and tools. Unlike fixed Chains, agentic workflows make real-time decisions, improving flexibility and automation.

In LangGraph, an agentic workflow lets a model, such as an LLM, control the execution flow of a graph based on the input and the current state.

![Agentic workflow: inputs (how is the world now?) and state (how has the world been since the session started?) feed an agent built from an LLM, memory, and tools, which produces the output (what actions to take?)](assets/06-agentic-workflows-with-langgraph/agentic-workflows.png)

### 2.1 Setting Up the Workflow

1. **Instantiate the Model:** Define an LLM and optionally bind tools to expand its capabilities.

   ```python
   llm_with_tools = llm.bind_tools([tool_a, tool_b, tool_c], tool_choice="auto")
   ```

2. **Initialize the Graph:** Create a `StateGraph` to track input, output, and intermediate data.

   ```python
   workflow = StateGraph(MessagesState)
   ```

   The state schema is the workflow's input and output schema, and every node and edge can read and modify the state. `MessagesState` is a prebuilt schema that simplifies message-based workflows; you can also define your own, as the `TypedDict` classes in section 3 do.

3. **Define Nodes:** Each node represents a step in the workflow, processing input and modifying the state.

   ```python
   def first_node(state):
       return {"results": f"Hello, {state['input']}!"}
   workflow.add_node(first_node)
   ```

   This snippet is schematic. `MessagesState` only has a `messages` key, so a node in a `StateGraph(MessagesState)` reads `state["messages"]` and returns `{"messages": [...]}`. Keys such as `input` and `results` require a custom state, like the `State` classes in section 3.

   A node receives the state as its first positional argument. It can optionally take a second positional argument, `config`, containing configurable parameters passed at run time; the course returns to `config` later. `add_node()` adds a node to the workflow, and when only a function is passed, the node's name is the function's name.

4. **Create Edges:** Define execution paths between nodes. LangGraph has two kinds:

   - **Normal edges** for sequential execution. Use `add_edge()` when the workflow should always go from one node to another:

     ```python
     workflow.add_edge("node_a", "node_b")
     ```

   - **Conditional edges** for branching based on the state. `add_conditional_edges()` takes the source node's name and a routing function, a callable that returns the name of the next node or nodes:

     ```python
     def routing_function(state):
         return "node_a" if state["action"] == "reverse" else "node_b"

     workflow.add_conditional_edges(START, routing_function, ["node_a", "node_b"])
     ```

     The optional third argument, `path_map`, accepts a **list or a dictionary**. A list such as `["node_a", "node_b"]` works when the router returns those exact node names; a dictionary such as `{"reverse": "node_a", "upper": "node_b"}` translates other return labels into node names. See section 4 for both forms and how to choose between them.

   Edges refer to nodes by their names as strings, not by the node functions themselves.

5. **Specify Start and End:** Ensure the workflow has a defined entry and exit.

   ```python
   workflow.add_edge(START, "node_a")
   workflow.add_edge("node_b", END)
   ```

   `START` and `END` are LangGraph's two special nodes. `START` determines which node runs first, and `END` marks the edges after which nothing else runs. An entry edge from `START` is required; edges to `END` are advisable as the graph's complexity increases.

6. **Compile the Workflow:** Validate structure before execution.

   ```python
   graph = workflow.compile()
   ```

   Compiling checks that everything is properly connected. It is also where advanced runtime arguments, such as checkpointers and breakpoints, are specified. A graph must be compiled before it can be used.

### 2.2 Executing and Visualizing

Invoke the workflow with input and configuration.

```python
graph.invoke({"input": "Some input"})
```

The compiled graph processes the state step by step, following the defined nodes and edges.

Use Mermaid diagrams to visualize the process for debugging and documentation. Mermaid is a JavaScript-based diagramming tool that turns text-based definitions into diagrams, which makes workflows easy to document and keep up to date as they evolve. In a notebook, the demo displays the graph with:

```python
from IPython.display import Image, display

display(Image(graph.get_graph().draw_mermaid_png()))
```

### 2.3 Final Thoughts

LangGraph enables dynamic, AI-driven workflows by combining state tracking, flexible decision-making, and structured execution. By integrating nodes, edges, and visualization, developers can create scalable, intelligent automation.

## 3. Simple Workflows with LangGraph

### 3.1 Overview

This demo introduces the basics of creating sequential workflows using LangGraph. It starts with simple data processing examples, then moves to a more realistic use case involving LLMs for question answering.

### 3.2 Basic Data Processing Workflow

#### 3.2.1 State Definition

- A `State` class is created by extending `TypedDict`.
- State holds:
  - `input`: integer
  - `output`: integer

```python
class State(TypedDict):
  input: int
  output: int
```

#### 3.2.2 Node A

- Processes the `input` value.
- Adds a random offset (1–10) to the input.
- Updates the `output` field.

```python
def node_a(state):
  offset = random.randint(1, 10)
  output = state["input"] + offset
  return {"output": output}
```

#### 3.2.3 Node B

- Takes the `output` of Node A as its input.
- Adds another random offset.
- Updates the `output` field again.

```python
def node_b(state):
  offset = random.randint(1, 10)
  output = state["output"] + offset
  return {"output": output}
```

#### 3.2.4 Workflow Construction

- A `StateGraph` is created.
- Nodes are added.
- Edges are set:
  - `START → node_a → node_b → END`

```python
from langgraph.graph import StateGraph, START, END

workflow = StateGraph(State)
workflow.add_node("node_a", node_a)
workflow.add_node("node_b", node_b)
workflow.add_edge(START, "node_a")
workflow.add_edge("node_a", "node_b")
workflow.add_edge("node_b", END)
```

`START` and `END` are constants imported from `langgraph.graph` that mark the graph's entry and exit points. Plain strings such as `"start"` or `"end"` would be treated as node names and fail, because no such nodes exist.

#### 3.2.5 Execution Example

- Input: 1
- Example run:
  - Node A: 1 + offset 1 → output 2
  - Node B: 2 + offset 6 → output 8
- Each run may vary due to random offsets.

### 3.3 LLM-Based Workflow

#### 3.3.1 State Definition

- A second `State` class is created for the LLM use case:
  - `question`: string
  - `response`: string

```python
class State(TypedDict):
  question: str
  response: str
```

#### 3.3.2 LLM Node

- A node uses a chat LLM to answer Pokémon-related questions.
- Composes messages:
  - `SystemMessage`: "You are a Pokémon specialist."
  - `HumanMessage`: User-provided question.
- The model generates a response which is stored in the state.

```python
def model_node(state):
  messages = [
      SystemMessage(content="You are a Pokémon specialist."),
      HumanMessage(content=state["question"])
  ]
  response = llm.invoke(messages)
  return {"response": response.content}
```

#### 3.3.3 Workflow Construction

- Only one node (`model`) is added.
- Edges:
  - `START → model → END`

```python
workflow = StateGraph(State)
workflow.add_node("model", model_node)
workflow.add_edge(START, "model")
workflow.add_edge("model", END)
```

#### 3.3.4 Execution Example

- Question: "What is the name of Ash's first Pokémon?"
- Correct output: "Ash's first Pokémon is Pikachu."

### 3.4 Key Concepts Highlighted

- **Sequential flow:** Data passes from one node to the next.
- **TypedDict states:** Enforce predictable data structure across nodes.
- **Node outputs feed node inputs:** Node A’s output becomes Node B’s input.
- **Graphs vs. Chains:** Unlike LangChain chains, LangGraph explicitly defines nodes and edges for modular flow control.
- **Random vs. Deterministic processing:** Shows use of randomness in basic workflows and structured, reproducible behavior in LLM flows.

### 3.5 Conclusion

- LangGraph enables building modular, sequential workflows for both simple data tasks and complex AI-driven applications.
- It sets a strong foundation for more advanced multi-node and multi-agent workflows.

## 4. Routing Functions and Conditional Edges

### 4.1 What a Routing Function Does

A normal edge fixes the next step: `workflow.add_edge("node_a", "node_b")` always sends execution from `node_a` to `node_b`. A conditional edge chooses the next step at run time by calling a **routing function** with the current state.

In the [router exercise](../exercises/06-langgraph-router-starter.ipynb), the input includes an `action`: `"reverse"` should select `node_a`, while `"upper"` should select `node_b`. This decision needs no LLM; ordinary Python conditions are enough.

Keep the two return values distinct:

- A processing node returns a state update, such as `{"output": "olleh"}`.
- A routing function returns a destination or a label identifying a destination, such as `"node_a"` or `"reverse"`.

The router's return value controls execution. It is not written into the state, and the router does not need to be registered with `add_node()`.

### 4.2 Choosing source, path, and path_map

The registration has this structure:

```python
workflow.add_conditional_edges(
    source=START,
    path=routing_function,
    path_map={"node_a": "node_a", "node_b": "node_b"},
)
```

Choose the arguments in this order:

1. **`source`: Where should the decision happen?** Use `START` to choose the first processing node from the initial input. Use a registered node name, such as `"classify"`, to choose what happens after that node finishes; the router then sees the state including that node's updates.
2. **`path`: Which callable makes the decision?** Pass the function itself: `path=routing_function`. LangGraph calls it with the state during execution. Do not pass `"routing_function"` (a string) or `routing_function(state)` (an immediate call).
3. **`path_map`: How do the returned values identify destinations?** This argument accepts **either a list or a dictionary**. Use a list when the router returns destination node names directly. Use a dictionary when you need to translate return labels into destination names: each **key is a possible router return value**, and its **value is the destination's registered node name**, or `END` to stop that branch.

The parameter names `source`, `path`, and `path_map` belong to the API. The function name `routing_function` is your choice: `choose_action` would work just as well if passed as `path=choose_action`.

For a dictionary, the relationship is:

```text
current state → path(state) → returned value → path_map[returned value] → destination
```

`path_map` does not inspect `state["action"]` itself. It translates whatever `path` returns. It also does not choose a destination by list position.

### 4.3 Returning Node Names or Action Labels

#### 4.3.1 Return Node Names Directly

This version matches the exercise's routing function:

```python
def routing_function(state: State) -> Literal["node_a", "node_b"]:
    if state["action"] == "reverse":
        return "node_a"
    elif state["action"] == "upper":
        return "node_b"
    raise ValueError(f"Unsupported action: {state['action']!r}")
```

Because it returns node names, use an identity mapping:

```python
workflow.add_conditional_edges(
    source=START,
    path=routing_function,
    path_map={"node_a": "node_a", "node_b": "node_b"},
)
```

For this case, the list form is equivalent:

```python
workflow.add_conditional_edges(
    source=START,
    path=routing_function,
    path_map=["node_a", "node_b"],
)
```

A list is shorthand for mapping each listed name to itself:

```python
# These two path_map arguments are equivalent:
path_map=["node_a", "node_b"]
path_map={"node_a": "node_a", "node_b": "node_b"}
```

Its order is irrelevant: `["node_b", "node_a"]` behaves the same way. The router must return `"node_a"` or `"node_b"`, not an index such as `0` or `1`.

A list cannot express a translation from `"reverse"` to `"node_a"`. If the router returns `"reverse"` or `"upper"`, use the dictionary shown in section 4.3.2. Passing `["reverse", "upper"]` would identify destinations named `"reverse"` and `"upper"`; it would not associate them with `node_a` and `node_b`.

You can also omit `path_map` when the router returns actual destination names:

```python
workflow.add_conditional_edges(START, routing_function)
```

The `Literal` return annotation above describes the possible destinations and helps LangGraph draw the branches accurately when no explicit map is supplied. Without a map or suitable return annotation, the visualization may show connections to every node. An annotation does not validate actual input values at run time.

#### 4.3.2 Return Action Labels and Map Them to Nodes

Alternatively, return the action itself after checking it:

```python
def route_by_action(state: State) -> Literal["reverse", "upper"]:
    if state["action"] == "reverse":
        return "reverse"
    elif state["action"] == "upper":
        return "upper"
    raise ValueError(f"Unsupported action: {state['action']!r}")


workflow.add_conditional_edges(
    source=START,
    path=route_by_action,
    path_map={"reverse": "node_a", "upper": "node_b"},
)
```

Here the keys must be `"reverse"` and `"upper"`, because those are the router's return values. The values remain `"node_a"` and `"node_b"`, because those are the registered destinations.

Use this registration **instead of** the preceding one. Both designs implement the same behavior; choose one consistent pairing of router and map. Returning `"node_a"` with a map keyed only by `"reverse"` and `"upper"` fails because the returned key is absent.

### 4.4 Complete Router Example

This self-contained version returns node names directly:

```python
from typing import Literal, TypedDict

from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    input: str
    action: Literal["reverse", "upper"]
    output: str


def node_a(state: State):
    return {"output": state["input"][::-1]}


def node_b(state: State):
    return {"output": state["input"].upper()}


def routing_function(state: State) -> Literal["node_a", "node_b"]:
    if state["action"] == "reverse":
        return "node_a"
    elif state["action"] == "upper":
        return "node_b"
    raise ValueError(f"Unsupported action: {state['action']!r}")


workflow = StateGraph(State)
workflow.add_node("node_a", node_a)
workflow.add_node("node_b", node_b)

workflow.add_conditional_edges(
    source=START,
    path=routing_function,
    path_map={"node_a": "node_a", "node_b": "node_b"},
)
workflow.add_edge("node_a", END)
workflow.add_edge("node_b", END)

graph = workflow.compile()

result = graph.invoke({"input": "hello", "action": "reverse", "output": ""})
# {"input": "hello", "action": "reverse", "output": "olleh"}
```

Each invocation takes one branch:

```text
                   ┌─ "reverse" → node_a ─┐
START → router ────┤                      ├→ END
                   └─ "upper"   → node_b ─┘
```

The router in this diagram represents the conditional-edge decision, not an additional processing node.

### 4.5 State Before and After Routing

For the reverse invocation above, execution proceeds as follows:

1. Initial state: `{"input": "hello", "action": "reverse", "output": ""}`.
2. The router reads `action` and returns `"node_a"`. The state is unchanged.
3. `path_map["node_a"]` selects the node registered as `"node_a"`.
4. `node_a` receives the state and returns `{"output": "olleh"}`.
5. LangGraph applies that update. With this schema's default replacement behavior, the final state is `{"input": "hello", "action": "reverse", "output": "olleh"}`.
6. The edge from `node_a` reaches `END`.

Only the processing node supplies a state update. The original `input` and `action` remain in the state.

### 4.6 Invalid Actions and Common Mistakes

- **Handle unsupported actions explicitly.** If neither condition matches and there is no final branch, Python returns `None`, which is not a configured destination here. The example raises `ValueError` with a useful message; a user-facing application could catch it and ask for a valid action. The `!r` conversion uses `repr()` to expose quotes and escaped characters in that message.
- **Do not rely on `Literal` for runtime validation.** `TypedDict` and `Literal` supply type information; they do not prevent a caller from supplying `"lower"`.
- **Use an error node when failure should be graph output.** A router can return an `"invalid"` label mapped to a registered error-handling node. That node can return an error message in `output`, then go to `END`. Mapping `"invalid"` directly to `END` stops the branch but does not itself write an error message.
- **Match registered names.** After `workflow.add_node("node_a", node_a)`, routing refers to the string `"node_a"`, not the function object `node_a`.
- **Avoid an extra unconditional edge from the same source.** Adding `workflow.add_edge(START, "node_a")` alongside this conditional entry can schedule `node_a` regardless of the router's choice. The conditional edge already defines the entry route.
- **Distinguish alternatives from multiple destinations.** Listing two names in `path_map` declares possible routes. Returning a list such as `["node_a", "node_b"]` from the router requests both destinations; these two example nodes would then compete to update the same `output` key without a reducer.

See the official [conditional-edge documentation](https://docs.langchain.com/oss/python/langgraph/graph-api#conditional-edges) and [`add_conditional_edges` implementation and API notes](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/graph/state.py) for the routing contract and mapping options.
