# Creating a Simple LangChain Application

## Table of contents

- [1. Introduction to LangChain](#1-introduction-to-langchain)
  - [1.1 Why Use LangChain?](#11-why-use-langchain)
  - [1.2 Core Components](#12-core-components)
    - [Models](#models)
    - [Messages](#messages)
  - [1.3 Configuring OpenAI Credentials](#13-configuring-openai-credentials)
  - [1.4 Final Thoughts](#14-final-thoughts)
- [2. Chat history and prompt templates](#2-chat-history-and-prompt-templates)
  - [2.1 Building Stateful Interactions with LLMs](#21-building-stateful-interactions-with-llms)
  - [2.2 Conversation Structure and Memory](#22-conversation-structure-and-memory)
  - [2.3 Few-Shot Prompting for Better Responses](#23-few-shot-prompting-for-better-responses)
  - [2.4 Prompt Templates](#24-prompt-templates)
    - [2.4.1 Basic Prompt Templates](#241-basic-prompt-templates)
    - [2.4.2 ChatPromptTemplates](#242-chatprompttemplates)
    - [2.4.3 Few-Shot Prompt Templates](#243-few-shot-prompt-templates)
  - [2.5 Final Thoughts](#25-final-thoughts)

## 1. Introduction to LangChain

LangChain is a framework for building applications powered by large language models (LLMs). It simplifies LLM integration, making it easier to develop AI-driven solutions like chatbots, retrieval-augmented generation (RAG) systems, document summarization tools, and autonomous agents.

### 1.1 Why Use LangChain?

LangChain provides abstractions that connect LLMs with various tools, including:

- Cloud storage services for managing data.
- Web scraping tools for fetching real-time information.
- Vector databases for efficient search and retrieval.

This flexibility allows developers to focus on building AI solutions rather than handling complex integrations.

### 1.2 Core Components

LangChain supports multiple programming languages, including Python, JavaScript, and TypeScript. This lesson focuses on the Python libraries.

#### Models

- LangChain supports multiple LLM providers, such as OpenAI and Anthropic.
- Uses lightweight integration packages like `langchain-openai` or `langchain-anthropic`.
- Simplifies model interaction with the `invoke()` method, handling messages efficiently.

#### Messages

LangChain standardizes communication with models through message objects:

- `HumanMessage` – Represents user input.
- `AIMessage` – Represents model responses.
- `SystemMessage` – Provides additional instructions.
- `ToolMessage` – Used for function calling.

Example:

```python
llm.invoke([HumanMessage(content="What’s the capital of Brazil?")])
```

For convenience, LangChain automatically converts text inputs into the correct format.

### 1.3 Configuring OpenAI Credentials

`ChatOpenAI` looks for the `OPENAI_API_KEY` environment variable. Store the
key in a local `.env` file instead of hard-coding it in Python:

```dotenv
OPENAI_API_KEY=your-api-key
```

Load the file before creating the model:

```python
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

llm = ChatOpenAI(model="gpt-4o-mini")
```

`load_dotenv()` adds the values from `.env` to the process environment.
`ChatOpenAI` then reads `OPENAI_API_KEY` automatically, so the `api_key`
argument does not need to be passed explicitly.

The credential flow can also be made explicit. Wrapping the key in
`SecretStr` helps prevent it from being exposed in object representations:

```python
import os

from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from pydantic import SecretStr

load_dotenv()

openai_api_key = SecretStr(os.environ["OPENAI_API_KEY"])
llm = ChatOpenAI(
    model="gpt-4o-mini",
    api_key=openai_api_key,
)
```

Both approaches use the same environment variable. Never hard-code or commit
an API key, and keep `.env` ignored by Git. The explicit approach is also used
in the [chatbot application exercise](../exercises/01-chatbot-application.ipynb).

### 1.4 Final Thoughts

LangChain provides a powerful and flexible foundation for LLM-based applications. Its structured approach simplifies model interactions, message handling, and system integration, allowing developers to build AI solutions efficiently. Understanding LLMs, messages, and workflows is key to making the most of LangChain’s capabilities.

## 2. Chat history and prompt templates

### 2.1 Building Stateful Interactions with LLMs

LLMs are stateless, meaning they do not remember previous interactions unless past messages are explicitly provided. To build cohesive conversations, applications must manage chat history and supply relevant context with each request.

### 2.2 Conversation Structure and Memory

A conversation history is represented as an ordered list of message objects.

The main message types are:

- `SystemMessage` – Defines the model's role or behavior.
- `HumanMessage` – Represents user input.
- `AIMessage` – Represents a model response.
- `ToolMessage` – Contains the result of a tool call in agent-based workflows.

```python
messages = [
    SystemMessage(content="You are a geography tutor"),
    HumanMessage(content="What's the capital of Brazil?"),
]

# Generate and store the first response
ai_message = llm.invoke(messages)
messages.append(ai_message)

# Add a new user message to the same history
messages.append(
    HumanMessage(content="What is it known for?")
)

# The model receives the complete conversation
ai_message = llm.invoke(messages)
messages.append(ai_message)
```

Because the complete `messages` list is passed to the model again, it can use
the earlier exchange to understand that “it” refers to Brazil’s capital. After
the second response, the list contains the system instruction and both
human–AI turns. This history exists only while the application retains the
list; it is not persistent storage.

### 2.3 Few-Shot Prompting for Better Responses

By programmatically structuring chat history, developers can create examples of ideal interactions, guiding the model toward better responses.

This technique, called few-shot prompting, improves performance by providing examples of desired behavior.

- More examples enhance response quality.
- Larger prompts increase costs and latency.

To manage these trade-offs, LangChain provides the `FewShotPromptTemplate`, but first, understanding prompt templates is essential.

### 2.4 Prompt Templates

#### 2.4.1 Basic Prompt Templates

Define a single-variable input prompt with a placeholder.

```python
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Tell me a joke about {topic}"
)
```

The prompt can be formatted in either of two ways. The `.format()` method
returns a string, which can be passed directly to the LLM:

```python
formatted_prompt = prompt.format(topic="Python")
response = llm.invoke(formatted_prompt)
```

Alternatively, invoking the prompt template returns a LangChain
`PromptValue`, which the LLM can also accept:

```python
formatted_prompt = prompt.invoke({"topic": "Python"})
response = llm.invoke(formatted_prompt)
```

Both approaches produce the prompt "Tell me a joke about Python." Calling
`prompt.invoke()` formats the template; it does not invoke the LLM.

#### 2.4.2 ChatPromptTemplates

Define prompts for structured conversations.

```python
template = ChatPromptTemplate([
        ("system", "You are a helpful AI bot. Your name is {name}."),
        ("human", "Hello, how are you doing?"),
        ("ai", "I'm doing well, thanks!"),
        ("human", "{user_input}"),
])
```

The same template can be created with the `from_messages()` class method:

```python
template = ChatPromptTemplate.from_messages([
        ("system", "You are a helpful AI bot. Your name is {name}."),
        ("human", "Hello, how are you doing?"),
        ("ai", "I'm doing well, thanks!"),
        ("human", "{user_input}"),
])
```

For this example, `ChatPromptTemplate(...)` and
`ChatPromptTemplate.from_messages(...)` are equivalent. The first calls the
constructor directly, while the second is a descriptive class method for
creating a template from a sequence of messages. Neither method invokes the
LLM.

#### 2.4.3 Few-Shot Prompt Templates

Combines multiple structured examples to guide the LLM’s reasoning.

Components:

- `examples`: List of example dictionaries (`input` → `thought` → `output`).
- `example_prompt`: A `PromptTemplate` defining the format for each example.
- `suffix`: A template appended after the formatted examples, typically
  containing the current question.

The `suffix` defines what appears at the end of the complete prompt. Its
`{input}` placeholder is replaced with the value supplied to
`few_shot_prompt.invoke()`. This places the examples first and the new question
last, where the model can respond to it using the examples as guidance.

The example dictionary keys are chosen by you and must match the
placeholders in `example_prompt`. Here, `thought` contains an explanation
of the example’s answer; it has no special meaning to LangChain and is
not required by `FewShotPromptTemplate`. You can rename or remove it,
provided you also update the placeholders and `input_variables` in
`example_prompt`. Its value is supplied in each example, not generated
by LangChain.

```python
examples = [
    {"input": "A train leaves City A...", "thought": "...", "output": "2 hours"},
    {"input": "A store applies a 20% discount...", "thought": "...", "output": "..."},
    ...
]

example_prompt = PromptTemplate(
    input_variables=["input", "thought", "output"],
    template="Question: {input}\nThought: {thought}\nResponse: {output}"
)

few_shot_prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    suffix="Question: {input}",
    input_variables=["input"]
)

formatted_prompt = few_shot_prompt.invoke({
    "input": "If today is Wednesday, what day will it be in 10 days?"
})

response = llm.invoke(formatted_prompt)
```

The call to `few_shot_prompt.invoke()` formats a complete prompt by placing the
few-shot examples before the current user question. It does not call the LLM.
The call to `llm.invoke()` then sends that complete prompt to the model, so the
examples can guide its response. Calling `llm.invoke()` directly with only the
question would omit the few-shot examples.

The result shows the model following the reasoning steps provided in the examples and outputting: "Saturday."

### 2.5 Final Thoughts

By managing chat history, structuring prompts, and leveraging few-shot learning, developers can build ChatGPT-like applications with better responses and task-specific optimizations. These tools provide the foundation for more powerful and interactive AI applications.
