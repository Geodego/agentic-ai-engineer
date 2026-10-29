# From LLM Calls to Agents

## Table of contents

- [1. introduction to Agentic Frameworks](#1-introduction-to-agentic-frameworks)
  - [1.1 Introduction to Understanding Agentic Systems](#11-introduction-to-understanding-agentic-systems)
  - [1.2 Why Agentic AI?](#12-why-agentic-ai)
  - [1.3 Example](#13-example)
  - [1.4 What to Expect in This Lesson](#14-what-to-expect-in-this-lesson)
- [2. AI Agents Landscape and Real World Applications](#2-ai-agents-landscape-and-real-world-applications)
  - [2.1 Market Momentum](#21-market-momentum)
  - [2.2 Three Waves of AI](#22-three-waves-of-ai)
  - [2.3 Real-World Applications](#23-real-world-applications)
  - [2.4 Implications for Work](#24-implications-for-work)
- [3. From LLM Calls to Agents](#3-from-llm-calls-to-agents)
  - [3.1 Understanding AI Agents and Their Levels of Autonomy](#31-understanding-ai-agents-and-their-levels-of-autonomy)
  - [3.2 Levels of Agentic AI](#32-levels-of-agentic-ai)
  - [3.3 Choosing the Right Approach](#33-choosing-the-right-approach)
- [4. Agentic Design Patterns](#4-agentic-design-patterns)
  - [4.1 Enhancing LLM Performance with Design Patterns](#41-enhancing-llm-performance-with-design-patterns)
  - [4.2 The 4 Design Patterns for AI Agents](#42-the-4-design-patterns-for-ai-agents)
  - [4.3 Choosing the Right Pattern](#43-choosing-the-right-pattern)

## 1. introduction to Agentic Frameworks

### 1.1 Introduction to Understanding Agentic Systems

AI is evolving from reactive tools to autonomous systems capable of anticipating needs, executing tasks, and even collaborating with other AI agents. These agentic systems extend generative AI capabilities by making decisions, using tools, and refining their outputs.

### 1.2 Why Agentic AI?

Traditional AI provides static responses—it’s like a GPS giving directions.

Agentic AI, on the other hand, executes tasks autonomously—it’s like a self-driving car handling the journey for you.

### 1.3 Example

A marketing team wants insights on potential customers but only has an earnings call transcript.

An agentic system listens, analyzes, and summarizes key insights before generating an actionable report for sales reps.

This automates complex workflows, making AI not just a tool but an active participant in decision-making.

### 1.4 What to Expect in This Lesson

This lesson focuses on how to build AI Agents that go beyond single LLM calls.

- Learn how to assign tools to AI models for executing external functions.
- Explore how agents can create execution plans instead of just responding to queries.
- Understand how self-reflection mechanisms improve agent accuracy.
- Gain hands-on experience designing AI-driven workflows.
- Learn how to choose the right agentic approach for different applications.

By the end, you’ll have a strong foundation in AI agent design and will be able to apply agentic workflows effectively across various domains.

## 2. AI Agents Landscape and Real World Applications

### 2.1 Market Momentum

The global AI agents market is projected to grow from approximately \$5.1 billion in 2024 to \$47.1 billion by 2030. Agent offerings from Salesforce, Google, Oracle, Retool, and Zapier—along with significant startup funding—reflect the belief that LLMs and traditional robotic process automation (RPA) are not sufficient for fully autonomous, end-to-end workflows.

### 2.2 Three Waves of AI

AI has progressed through three major waves:

1. **Rule-based systems:** Emerged in the early 1950s.
2. **Predictive models:** Dominated from the 1990s through the 2010s.
3. **Deep learning and agentic AI:** Advances in GPUs and deep learning enabled generative AI, LLMs, conversational applications, and systems that can execute tasks and interact with other agents.

### 2.3 Real-World Applications

- **Marketing:** Analyze trends and customer behavior, create personalized content, schedule social posts, and optimize advertising spend in real time.
- **Shopping:** Recommend products, compare prices, and assist customers through checkout.
- **Customer support:** Answer routine questions, troubleshoot common issues, reset passwords, and track orders so human agents can focus on complex cases.
- **Financial services and insurance:** Detect fraud, assess risk, evaluate financial health, and provide personalized financial or investment guidance.
- **Healthcare:** Support diagnosis by analyzing patient data and medical literature, manage appointments, send medication reminders, and provide personalized health tips.

### 2.4 Implications for Work

The shift to agentic AI is not only about adopting new technology; it requires redesigning workflows so intelligent agents can automate, replace, or enhance individual components. The future of work will depend on how effectively organizations design, implement, and collaborate with these agents to improve efficiency, innovation, and human–AI integration.

## 3. From LLM Calls to Agents

### 3.1 Understanding AI Agents and Their Levels of Autonomy

Defining an agent is not straightforward. Traditionally, an agent is a system that interacts with its environment by collecting data and performing tasks through actuators. A vacuum robot, for example, perceives its surroundings with cameras and sensors, then uses its wheels and vacuum extractor to clean the environment.

Under this broad definition, a tool such as ChatGPT can also be considered an agent: it perceives user queries and responds through text generation. However, a human must interpret its responses and take action, making human intervention a bottleneck.

A more recent, application-oriented definition describes an AI agent as a system that uses an LLM to control application flow. Some systems follow predefined steps, while others make increasingly autonomous decisions. Agentic behavior is therefore best understood as a spectrum rather than a strict distinction between agents and non-agents.

### 3.2 Levels of Agentic AI

Different use cases require different levels of autonomy. The more control given to an AI system, the more “agentic” it becomes.

![Agentic levels from code to autonomous systems as control given to the system increases](assets/04-from-llm-calls-to-agents/agentic-levels.png)

- **Code:** Explicitly code every step to retain full control over decisions. This is the safest option for critical tasks such as deleting user records.
- **LLM Call:** Single-step responses using an LLM. Works well for FAQ chatbots.
- **Chain:** Multi-step processes in a fixed sequence, where each step receives the previous step's output. For example: clean text → summarize it → output it as JSON.
- **Router:** Multi-step tasks with branching decisions but no loops. For example, a customer support system can classify a request, then either answer it or escalate it to a human.
- **State Machines:** Workflows with loops and decisions based on the current and previous states. For example: generate a social media draft → review it → publish it if approved or return it for revision until it is ready.
- **Autonomous:** Systems that initiate actions and make decisions without user input. They should only control tasks where independent action is safe and appropriate safeguards are in place, such as tracking office supplies and ordering replacements when needed.

### 3.3 Choosing the Right Approach

Increasing a system's autonomy also increases the difficulty and cost of deploying, operating, and maintaining it. Understanding the problem, its risks, and the amount of control it requires helps select the appropriate agentic level while using time and resources effectively.

## 4. Agentic Design Patterns

### 4.1 Enhancing LLM Performance with Design Patterns

Large language models can generate responses without examples using zero-shot prompting, relying on their training knowledge. While larger models tend to perform better in this setting, research shows that design patterns significantly improve their effectiveness.

For example, GPT-3.5 achieved only 48.1% accuracy on the HumanEval coding benchmark using zero-shot prompting. But with an agentic workflow, performance increased to 95.1%.

### 4.2 The 4 Design Patterns for AI Agents

To address challenges like low reliability and unpredictability, AI agents can follow structured design patterns. These patterns enhance performance and improve outcomes.

- **Reflection:** The model generates output, evaluates its quality, and refines it in cycles. Useful for improving software documentation or debugging code.
- **Tool Use:** The model interacts with external systems like APIs or databases. Helps fetch real-time data, perform calculations, or run code.
- **Planning:** The model breaks down tasks into steps, creating a structured approach to problem-solving. Ideal for complex workflows requiring multiple decisions.
- **Multi-agent Collaboration:** Multiple AI agents work together, each specializing in different tasks. Similar to a team of experts handling a project.

### 4.3 Choosing the Right Pattern

By selecting the right design pattern, AI agents become more reliable and capable of handling more complex tasks efficiently. Applying these patterns improves performance, enhances accuracy, and ensures better results in real-world applications.
