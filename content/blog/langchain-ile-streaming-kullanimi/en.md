---
title: "LangChain Streaming: updates, messages, custom, and v2"
description: "Stream create_agent runs in LangChain with updates, messages, and custom modes, get_stream_writer, version='v2' StreamPart dicts, and streaming controls."
date: 2026-12-09
topic: ai
tags: [langchain, streaming, agents, python]
draft: false
---

Waiting for an agent to finish a complete answer can take several seconds, and sometimes much longer once tool calls are involved. Without streaming, the user just stares at an empty spinner. **LangChain's streaming system emits every agent step and generated token in real time, removing that dead waiting time.**

In our [tool definition guide](/en/blog/langchain-ile-tool-tanimlama) and the [MCP series](/en/blog/langchain-ile-mcp-kullanimi), we gave our agents access to external tools and servers. In this series, we focus on delivering those agent outputs to users as they happen.

> **Scope of this article:** Streaming spans three layers across LangChain, LangGraph, and Deep Agents, so we split it into a three-part series.
>
> 1. **LangChain Streaming Basics** (this article) – `updates`, `messages`, `custom` modes, the `version="v2"` format, and disabling streaming
> 2. [LangChain Streaming: Reasoning, Tool Calls, and HITL](/en/blog/langchain-streaming-gercek-senaryolar) – thinking tokens, structured output, guardrails, and human-in-the-loop
> 3. [LangGraph and Deep Agents Streaming](/en/blog/langgraph-ve-deep-agents-streaming) – extra graph modes, `nostream`, Python < 3.11 async caveats, and subagent tracking

## At a glance

| Property | Value |
|---|---|
| Core methods | `agent.stream()` (sync) and `agent.astream()` (async) |
| Core modes | `updates`, `messages`, `custom` |
| Recommended format | `version="v2"` (`StreamPart` dict: `type`, `ns`, `data`) |
| Minimum runtime | LangGraph 1.1+ (for `version="v2"`) |
| Custom progress data | `langgraph.config.get_stream_writer` |

## How does streaming work?

Under the hood, `create_agent` returns a compiled LangGraph graph. When we call `agent.stream()` instead of `agent.invoke()`, every step and LLM invocation inside that graph turns into a live event stream.

```text
user input
    │
    ▼
agent.stream(..., stream_mode=..., version="v2")
    │
    ├──► updates  ──► state updates after each step (model / tools)
    ├──► messages ──► LLM token chunks + metadata
    └──► custom   ──► arbitrary progress data emitted from tools or nodes
```

One nice detail is auto-streaming. Even when a node or agent calls `model.invoke()` internally, running `agent.stream(..., stream_mode="messages")` from the outside automatically switches the model into streaming mode. We do not have to rewrite internal agent code just to stream tokens.

## The v2 output format (`version="v2"`)

Introduced in LangGraph 1.1, `version="v2"` cleans up the biggest source of friction in streaming code. Under the default v1 format, a single mode returns raw data, multiple modes return `(mode, data)` tuples, and enabling subgraphs changes the shape again to `(ns, mode, data)` triples.

With `version="v2"`, every chunk uses the exact same `StreamPart` dictionary shape regardless of how many modes or subgraphs we enable:

```python
{
    "type": "updates",   # "updates" | "messages" | "custom" | ...
    "ns": (),            # subgraph namespace tuple (empty for the root agent)
    "data": ...,         # mode-specific payload
}
```

We will use `version="v2"` throughout this series. A single `if chunk["type"] == ...` branch handles every mode in one clean loop.

## Choosing the right stream mode

Most everyday LangChain streaming needs come down to three core modes.

| Mode | When it helps | `chunk["data"]` payload |
|---|---|---|
| `updates` | Showing which step the agent is in ("calling tool", "writing answer") | `{node_name: state_update}` dict |
| `messages` | Rendering LLM responses token by token | `(token, metadata)` tuple |
| `custom` | Emitting progress percentages or status text from slow tools | Whatever we pass to `writer(...)` |

## Tracking agent progress (`updates`)

Let's start small. With a single `get_weather` tool, `updates` emits three steps: the `model` node requests the tool call, the `tools` node returns the result, and the `model` node produces the final answer.

```python
from langchain.agents import create_agent
from langchain_core.utils.uuid import uuid7
from langgraph.checkpoint.memory import InMemorySaver

def get_weather(city: str) -> str:
    """Return weather for a given city."""
    return f"It is sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": str(uuid7())}}

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Istanbul?"}]},
    config=config,
    stream_mode="updates",
    version="v2",
):
    if chunk["type"] == "updates":
        for step, data in chunk["data"].items():
            print(f"step: {step}")
            print(f"content: {data['messages'][-1].content_blocks}")
```

**Expected output:**

```text
step: model
content: [{'type': 'tool_call', 'name': 'get_weather', 'args': {'city': 'Istanbul'}, 'id': 'call_9lBt...'}]
step: tools
content: [{'type': 'text', 'text': 'It is sunny in Istanbul!'}]
step: model
content: [{'type': 'text', 'text': 'It looks sunny in Istanbul.'}]
```

Here `thread_id` and `InMemorySaver` only persist conversation history; they are independent of `stream_mode`. For local development, `InMemorySaver()` is plenty, and we can omit it in the shorter examples below.

## Streaming LLM tokens (`messages`)

When we want tokens to appear as the model writes them, we use `stream_mode="messages"`. Each `chunk["data"]` is a `(token, metadata)` tuple, where `metadata["langgraph_node"]` tells us which node emitted it.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk

def get_weather(city: str) -> str:
    """Return weather for a given city."""
    return f"It is sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
)

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Istanbul?"}]},
    stream_mode="messages",
    version="v2",
):
    if chunk["type"] == "messages":
        token, metadata = chunk["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
```

Checking `isinstance(token, AIMessageChunk)` is worth keeping in place. The `messages` stream also yields `ToolMessage` objects from the `tools` node and occasional empty `content: []` chunks.

When working directly at the model level (`model.stream(...)`), we get the exact same `AIMessageChunk` objects and can sum them with `+` to build a full message:

```python
full = None
for chunk in model.stream("Why is the sky blue?"):
    full = chunk if full is None else full + chunk
print(full.content_blocks)
```

Inside `create_agent`, `token.content_blocks` gives us that same provider-normalized view for text, reasoning, and tool call blocks.

## Sending custom updates from tools (`custom`)

Sometimes we want to stream intermediate status updates from a slow tool, such as "Fetched 10/100 records" during a database query. We can call `get_stream_writer()` from `langgraph.config` and emit any payload we want:

```python
from langchain.agents import create_agent
from langgraph.config import get_stream_writer

def get_weather(city: str) -> str:
    """Return weather for a given city."""
    writer = get_stream_writer()
    writer(f"Looking up data for {city}...")
    writer(f"Data received for {city}.")
    return f"It is sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
)

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Istanbul?"}]},
    stream_mode="custom",
    version="v2",
):
    if chunk["type"] == "custom":
        print(chunk["data"])
```

**Expected output:**

```text
Looking up data for Istanbul...
Data received for Istanbul.
```

**There is one boundary to keep in mind.** A tool that calls `get_stream_writer()` cannot be invoked as a plain Python function outside a LangGraph execution context — it raises a `RuntimeError`. That is worth remembering when writing unit tests.

## Combining multiple stream modes

In a real UI, a single mode is rarely enough. We can pass a list to `stream_mode` to receive step transitions (`updates`), custom progress (`custom`), and tokens (`messages`) in the same loop.

```python
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Istanbul?"}]},
    stream_mode=["updates", "custom"],
    version="v2",
):
    if chunk["type"] == "updates":
        print("step update:", list(chunk["data"].keys()))
    elif chunk["type"] == "custom":
        print("custom status:", chunk["data"])
```

Because we are using `version="v2"`, moving from one mode to multiple modes does not change our loop structure. We only add another `elif chunk["type"] == ...` branch.

## Disabling streaming for a specific model

In multi-model systems, we may want to keep an internal model's output off the client stream, or handle a provider that does not support streaming. We can pass `streaming=False` when initializing the model:

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-6.1-sol",
    streaming=False,
)
```

Not every chat model integration exposes `streaming`. If an integration does not accept it, we can use `disable_streaming=True` instead, which is available on all chat models through the base class.

## Wrapping up

In this article, we covered the building blocks of `create_agent` streaming in LangChain: the unified `version="v2"` `StreamPart` format, the `updates`, `messages`, and `custom` modes, `get_stream_writer()`, and how to disable streaming when needed.

In the second article, we move on to real-world production scenarios: separating reasoning tokens, streaming structured output, tracking tool call chunks alongside completed messages, and combining human-in-the-loop approvals with streaming. See you in the next article.

## Sources

The APIs and `version="v2"` defaults described here may change across releases. It is a good habit to verify details for your installed version against the official documentation.

- [LangChain – Streaming](https://docs.langchain.com/oss/python/langchain/streaming) – `create_agent` stream modes and `version="v2"` guide
- [LangChain – Models (Stream)](https://docs.langchain.com/oss/python/langchain/models#stream) – `model.stream()`, `AIMessageChunk`, and `content_blocks`
- [LangGraph – Streaming](https://docs.langchain.com/oss/python/langgraph/streaming) – `StreamPart` specification and subgraph details
