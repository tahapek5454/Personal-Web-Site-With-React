---
title: "LangGraph and Deep Agents Streaming: Subgraphs and Subagents"
description: "Explore LangGraph stream modes (values, checkpoints, tasks, debug), nostream, Python < 3.11 async caveats, and Deep Agents subagent namespaces."
date: 2026-12-13
topic: ai
tags: [langgraph, deepagents, langchain, streaming, python]
draft: false
---

`create_agent` handles most everyday agent loops, yet custom `StateGraph` workflows and Deep Agents subagents raise new streaming questions. How do we silence a specific node's tokens, stream from a non-LangChain LLM SDK, or track parallel subagents separately? **LangGraph gives us that low-level control, and Deep Agents layers subagent-aware namespaces and lifecycle tracking on top of it.**

In [the first article](/en/blog/langchain-ile-streaming-kullanimi) we covered the core modes, and in [the second article](/en/blog/langchain-streaming-gercek-senaryolar) we looked at production scenarios on `create_agent`. In this final part, we focus on what LangGraph and Deep Agents add.

> **Scope of this article:** We skip repeating the basic `updates`, `messages`, and `custom` setup from the first two posts and focus directly on **the features unique to LangGraph and Deep Agents**.

## Extra stream modes in LangGraph

While LangChain's streaming docs center on three modes, LangGraph documents seven modes in total (and the source also includes a newer `"tools"` mode for tool lifecycle events).

| Mode | `StreamPart` type | What it emits | Checkpointer required? |
|---|---|---|---|
| `values` | `ValuesStreamPart` | Full state snapshot after each step (starts with initial input state) | No |
| `updates` | `UpdatesStreamPart` | Only the changed keys returned by each node | No |
| `messages` | `MessagesStreamPart` | `(message_chunk, metadata)` tuples | No |
| `custom` | `CustomStreamPart` | Arbitrary data emitted via `get_stream_writer()` | No |
| `checkpoints` | `CheckpointStreamPart` | Checkpoint events in the same format as `get_state()` | **Yes** |
| `tasks` | `TasksStreamPart` | Task start and finish events with results and errors | **Yes** |
| `debug` | `DebugStreamPart` | Combines `checkpoints` + `tasks` + extra metadata | No |

Under `version="v2"`, `ValuesStreamPart` also carries an `interrupts` field, and Pydantic or dataclass state schemas are coerced back into model instances in `chunk["data"]`. Likewise, `graph.invoke(..., version="v2")` returns a `GraphOutput` with `.value` and `.interrupts` instead of a plain dictionary.

## Filtering tokens by node and tag (including `nostream`)

When a graph invokes multiple LLMs, we do not always want every call streamed to the client. LangGraph gives us three ways to control what gets through:

- **Filter by node name:** check `metadata["langgraph_node"] == "write_poem"` to keep tokens from a single node.
- **Filter by tag:** attach `tags=["joke"]` in `init_chat_model(...)` and inspect `metadata["tags"]`.
- **Suppress completely with `nostream`:** omit an internal helper or classifier model from `messages` mode entirely.

```python
from typing import Any, TypedDict
from langchain_anthropic import ChatAnthropic
from langgraph.graph import START, StateGraph

stream_model = ChatAnthropic(model_name="claude-haiku-4-5-20251001")
internal_model = ChatAnthropic(model_name="claude-haiku-4-5-20251001").with_config(
    {"tags": ["nostream"]}
)

class State(TypedDict):
    topic: str
    answer: str
    notes: str

def answer(state: State) -> dict[str, Any]:
    r = stream_model.invoke([{"role": "user", "content": f"Reply briefly about {state['topic']}"}])
    return {"answer": r.content}

def internal_notes(state: State) -> dict[str, Any]:
    # Tokens from this model are omitted from stream_mode="messages" because of nostream
    r = internal_model.invoke([{"role": "user", "content": f"Private notes on {state['topic']}"}])
    return {"notes": r.content}

graph = (
    StateGraph(State)
    .add_node("write_answer", answer)
    .add_node("internal_notes", internal_notes)
    .add_edge(START, "write_answer")
    .add_edge("write_answer", "internal_notes")
    .compile()
)
```

`internal_notes` still executes and updates graph state normally, while its tokens never leak into the client's `messages` stream.

## Streaming from any non-LangChain LLM

If a node calls the raw OpenAI SDK or a custom HTTP streaming client instead of a LangChain chat model, `messages` mode cannot observe those tokens. We can bridge them cleanly through `custom` mode and `get_stream_writer()`:

```python
from langgraph.config import get_stream_writer

def call_arbitrary_model(state):
    writer = get_stream_writer()
    for chunk in your_custom_streaming_client(state["topic"]):
        writer({"custom_llm_chunk": chunk})
    return {"result": "completed"}
```

Consuming `graph.stream(..., stream_mode="custom", version="v2")` surfaces every chunk from our custom client in real time.

## Async caveat on Python < 3.11

If we run `astream()` on Python 3.10 or earlier, two technical limits apply because `asyncio.Task` did not yet support automatic context propagation:

1. We need to accept `config` in async nodes and pass it explicitly to `await model.ainvoke(..., config)`.
2. Instead of calling `get_stream_writer()`, we add `writer: StreamWriter` to the async node or tool signature, and LangGraph injects it automatically.

```python
from langgraph.types import StreamWriter

async def generate_joke(state: dict, writer: StreamWriter):
    writer({"status": "preparing"})
    return {"joke": f"A short joke about {state['topic']}"}
```

On Python 3.11 and newer, both workarounds are unnecessary.

## Subgraphs and what Deep Agents adds

Adding a compiled `create_agent` as a node inside a parent `StateGraph` turns it into a subgraph. **Without `subgraphs=True`, calling `stream_mode="messages"` on the parent graph will not emit tokens from the inner agent.**

Deep Agents (`create_deep_agent`) builds directly on that subgraph mechanism. The main agent spawns subagents as subgraphs through its `task` tool:

```text
Main Agent (ns = ())
   │
   ├──► model node: emits task(subagent_type="researcher") tool call
   │
   └──► tools node ──► Subagent subgraph (ns = ("tools:<task_id>",))
                          ├──► PatchToolCallsMiddleware.before_agent
                          ├──► model / tools steps
                          └──► result returns to main tools node as a ToolMessage
```

Three Deep Agents details stand out here:

- **Namespace convention:** Main agent events arrive with an empty tuple `()`. Subagent events carry `("tools:<task_id>",)`. That `<task_id>` is the Pregel task ID of the `tools` node, **not the `task` tool call ID**. To correlate reliably across parallel subagents, we can read `lc_subagent_tool_call_id` from subagent `messages` metadata (requires `deepagents>=0.7.33`).
- **Default middleware nodes:** `create_deep_agent` attaches built-in middleware such as filesystem, summarization, `PatchToolCallsMiddleware`, and `_ParentNotifierMiddleware`. Their hook nodes (like `PatchToolCallsMiddleware.before_agent`) appear in `updates`. Filtering with `INTERESTING_NODES = {"model", "tools"}` keeps UI output clean.
- **Subagent custom events:** With `subgraphs=True`, `get_stream_writer()` calls inside subagent tools also bubble up under `ns=("tools:<task_id>",)`.

## Multi-mode streaming and subagent tracking in Deep Agents

Checking `chunk["ns"]` is all we need to separate main agent and subagent events in one loop:

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    system_prompt="Delegate research requests to the researcher subagent.",
    subagents=[
        {
            "name": "researcher",
            "description": "Researches a topic in depth",
            "system_prompt": "Write a concise research summary.",
        },
    ],
)

INTERESTING_NODES = {"model", "tools"}

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Summarize recent quantum computing advances"}]},
    stream_mode=["updates", "messages", "custom"],
    subgraphs=True,
    version="v2",
):
    is_subagent = any(s.startswith("tools:") for s in chunk["ns"])
    source = "subagent" if is_subagent else "main"

    if chunk["type"] == "updates":
        for node_name in chunk["data"]:
            if node_name in INTERESTING_NODES:
                print(f"\n[{source}] step: {node_name}")

    elif chunk["type"] == "messages":
        token, metadata = chunk["data"]
        if token.content:
            print(token.content, end="", flush=True)

    elif chunk["type"] == "custom":
        print(f"\n[{source}] custom event:", chunk["data"])
```

If we want per-subagent status cards (`pending` → `running` → `complete`) in a UI, three signals cover the full lifecycle:

- **Pending:** the main `model` update emits a tool call named `task`.
- **Running:** the first event arrives from a `("tools:<task_id>",)` namespace (using `lc_subagent_tool_call_id` in `messages` metadata for exact matching when subagents run in parallel).
- **Complete:** the main `tools` update returns a `ToolMessage` with the matching `tool_call_id`.

When `interrupt_on` is configured in Deep Agents, interrupts also surface under `__interrupt__` in `updates` and resume through the same `Command(resume={"decisions": decisions})` loop — including interrupts triggered inside subagents.

## Wrapping up

With this article, we have wrapped up our streaming series across the LangChain ecosystem. All three parts are listed below:

1. [LangChain Streaming Basics](/en/blog/langchain-ile-streaming-kullanimi) – `updates`, `messages`, `custom`, and `version="v2"`
2. [LangChain Streaming: Reasoning, Tool Calls, and HITL](/en/blog/langchain-streaming-gercek-senaryolar) – production agent scenarios
3. **LangGraph and Deep Agents Streaming** (this article) – extra graph modes, `nostream`, Python < 3.11 async, and subagent tracking

In short, LangChain's three core modes cover most day-to-day agent UIs, LangGraph adds fine-grained filtering and debugging modes, and Deep Agents makes multi-subagent runs transparent through `subgraphs=True` and namespaces. In a future post, we can look at wiring these streams into React with `useStream`. See you in the next article.

## Sources

The APIs and middleware node names described here may change across releases. It is a good habit to verify details for your installed version against the official documentation.

- [LangGraph – Streaming](https://docs.langchain.com/oss/python/langgraph/streaming) – all stream modes, `version="v2"` migration table, `nostream`, and Python < 3.11 async
- [Deep Agents – Streaming](https://docs.langchain.com/oss/python/deepagents/streaming) – `subgraphs=True`, namespaces, and subagent lifecycle tracking
- [Deep Agents – Human-in-the-loop](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop#handle-interrupts-with-streaming) – stream-resume approval loop
- [LangChain – Streaming](https://docs.langchain.com/oss/python/langchain/streaming) – core agent streaming guide
