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

     The optional third argument, `path_map`, lists the possible destinations so LangGraph can validate and draw the graph.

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
