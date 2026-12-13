---
title: "LangChain Streaming: Reasoning, Tool Calls, and HITL"
description: "Stream reasoning tokens via content_blocks, ToolStrategy structured output, tool call chunks, guardrails, HITL interrupts, and sub-agents in LangChain."
date: 2026-12-11
topic: ai
tags: [langchain, streaming, agents, human-in-the-loop, python]
draft: false
---

Streaming plain text to the screen is the easy part. In real applications, we often need to render a model's thinking steps in a separate panel, show tool call arguments as they form, validate structured JSON output, or pause for human approval before a sensitive tool runs. **With LangChain's `content_blocks` standard and multi-mode streaming, we can handle all of these cleanly inside the same loop.**

In [the first article of this series](/en/blog/langchain-ile-streaming-kullanimi), we covered `updates`, `messages`, `custom`, and the `version="v2"` format. Here we walk through five practical scenarios that show up in production agents.

> **Scope of this article:** We focus on advanced `create_agent` streaming scenarios. Lower-level LangGraph modes (`checkpoints`, `tasks`, `debug`), `nostream`, and Deep Agents subagent streaming are covered in [the third article](/en/blog/langgraph-ve-deep-agents-streaming).

## Separating thinking (reasoning) tokens

Reasoning-capable models (such as Anthropic thinking or OpenAI reasoning) think through a problem before writing their final answer. LangChain normalizes these provider-specific formats into a single `"reasoning"` block type under `token.content_blocks`, so we do not have to write separate parsers per provider.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk
from langchain_anthropic import ChatAnthropic

def get_weather(city: str) -> str:
    """Return weather for a given city."""
    return f"It is sunny in {city}!"

model = ChatAnthropic(
    model_name="claude-sonnet-4-6",
    thinking={"type": "enabled", "budget_tokens": 5000},
)

agent = create_agent(model=model, tools=[get_weather])

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Istanbul?"}]},
    stream_mode="messages",
    version="v2",
):
    token, _metadata = chunk["data"]
    if not isinstance(token, AIMessageChunk):
        continue

    reasoning = [b for b in token.content_blocks if b["type"] == "reasoning"]
    text = [b for b in token.content_blocks if b["type"] == "text"]

    if reasoning:
        print(f"[thinking] {reasoning[0]['reasoning']}", end="")
    if text:
        print(text[0]["text"], end="")
```

**Expected output:**

```text
[thinking] The user is asking for Istanbul's weather. Let me call get_weather.
It is sunny in Istanbul!
```

Reasoning needs to be enabled on the model for these blocks to appear. In a UI, routing `reasoning` blocks to a collapsible "Thinking" drawer and `text` blocks to the main message bubble stays straightforward.

## Streaming structured output

When an agent returns a Pydantic model via `response_format=ToolStrategy(ContactInfo)`, we often want two things at once: watching the raw JSON fragments stream in, and receiving the validated Python object at the end.

Combining `stream_mode=["messages", "values"]` solves both. `messages` yields the tool call's argument chunks, while `values` emits full state snapshots where the validated result lives under `structured_response`.

```python
from langchain.agents import create_agent
from langchain.agents.structured_output import ToolStrategy
from langchain.messages import AIMessageChunk
from pydantic import BaseModel, Field

class ContactInfo(BaseModel):
    name: str = Field(description="The person's name")
    email: str = Field(description="The person's email")

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[],
    response_format=ToolStrategy(ContactInfo),
)

structured_response = None
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Extract contact info: Alice Smith, alice@example.com"}]},
    stream_mode=["messages", "values"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk):
            for tool_chunk in token.tool_call_chunks or []:
                print(tool_chunk.get("args") or "", end="")
    elif chunk["type"] == "values":
        structured_response = chunk["data"].get("structured_response")

print("\nValidated output:", structured_response)
```

One detail is worth noting here. The `args` chunks from `messages` are raw JSON fragments (`'{"'`, `'name'`, `'":"'`) and may also include other tool calls. We should **always read the final validated object from `structured_response` in the `values` stream**. If we use a provider's native structured output strategy instead of `ToolStrategy`, tool call chunks will not appear, but `structured_response` is still in the exact same place.

## Tool call chunks and completed messages

When a model invokes a tool, it streams the arguments incrementally. To show partial arguments as they arrive and also receive the parsed `tool_calls` list once complete, we can combine `["messages", "updates"]`:

```python
from langchain.agents import create_agent
from langchain.messages import AIMessage, AIMessageChunk, AnyMessage, ToolMessage

def get_weather(city: str) -> str:
    """Return weather for a given city."""
    return f"It is sunny in {city}!"

agent = create_agent("openai:gpt-6.1-sol", tools=[get_weather])

def render_chunk(token: AIMessageChunk) -> None:
    if token.text:
        print(token.text, end="|")
    if token.tool_call_chunks:
        print(token.tool_call_chunks)

def render_completed(message: AnyMessage) -> None:
    if isinstance(message, AIMessage) and message.tool_calls:
        print(f"Completed tool calls: {message.tool_calls}")
    if isinstance(message, ToolMessage):
        print(f"Tool response: {message.content_blocks}")

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Ankara?"}]},
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk):
            render_chunk(token)
    elif chunk["type"] == "updates":
        for source, update in chunk["data"].items():
            if source in ("model", "tools"):
                render_completed(update["messages"][-1])
```

What if an LLM call is not written to the agent's main `messages` state — for example, a safety guardrail model running inside `@after_agent`? Its completed message will not show up in `updates`. We have two ways to handle that:

- **Emit it via `get_stream_writer()` inside middleware:** call `stream_writer(result)` in the guardrail and listen to `stream_mode=["messages", "updates", "custom"]`.
- **Aggregate chunks in the loop and watch for the last chunk:** sum `AIMessageChunk` objects with `+` and inspect `full_message` when `token.chunk_position == "last"`.

```python
full_message = None
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Ankara?"}]},
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk):
            full_message = token if full_message is None else full_message + token
            if token.chunk_position == "last":
                if full_message.tool_calls:
                    print(f"Completed tool calls: {full_message.tool_calls}")
                full_message = None
```

The second approach needs no extra middleware code, which makes it the simpler option in most cases.

## Streaming with human-in-the-loop approvals

When an agent needs to pause for approval before calling a sensitive tool, we attach `HumanInTheLoopMiddleware` and a `checkpointer`. During streaming, the flow looks like this:

```text
1. agent.stream(input)  ──► tokens stream ──► updates["__interrupt__"] arrives (pauses)
2. User approves, edits, or rejects
3. agent.stream(Command(resume=...)) ──► streaming continues from where it stopped
```

Here is how we catch the interrupt while streaming:

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.messages import AIMessageChunk
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

agent = create_agent(
    "openai:gpt-6.1-sol",
    tools=[get_weather],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"get_weather": True})],
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "approval-thread-1"}}
interrupts = []

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Check the weather in Istanbul and Izmir."}]},
    config=config,
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
    elif chunk["type"] == "updates":
        if "__interrupt__" in chunk["data"]:
            interrupts.extend(chunk["data"]["__interrupt__"])
            for req in chunk["data"]["__interrupt__"][0].value["action_requests"]:
                print("\nApproval needed:", req["description"])
```

In the default batched mode, all pending tool calls arrive inside a single interrupt, and we resume with `Command(resume={"decisions": [...]})` ordered to match `action_requests`. If we opt into `HumanInTheLoopMiddleware(..., interrupt_mode="per_call")`, each gated call raises its own interrupt and we respond by ID with `{interrupt.id: {"type": "approve"}}`.

```python
# Edit the first call and approve the second
decisions = [
    {"type": "edit", "edited_action": {"name": "get_weather", "args": {"city": "Istanbul, TR"}}},
    {"type": "approve"},
]

for chunk in agent.stream(
    Command(resume={"decisions": decisions}),
    config=config,
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
```

Keeping the decision list in the exact same order as `action_requests` matters; otherwise we end up approving or editing the wrong tool call.

## Separating sub-agent streams

When a supervisor agent invokes another agent through a tool, we need to know which agent produced each token. The simplest way in LangChain is passing `name=` to every `create_agent` call and enabling `subgraphs=True`.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk

weather_agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    name="weather_agent",
)

def call_weather_agent(query: str) -> str:
    """Ask the weather agent."""
    result = weather_agent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].text

supervisor = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[call_weather_agent],
    name="supervisor",
)

current_agent = None
for chunk in supervisor.stream(
    {"messages": [{"role": "user", "content": "What is the weather in Istanbul?"}]},
    stream_mode=["messages", "updates"],
    subgraphs=True,
    version="v2",
):
    if chunk["type"] == "messages":
        token, metadata = chunk["data"]
        if agent_name := metadata.get("lc_agent_name"):
            if agent_name != current_agent:
                print(f"\n[{agent_name}] ", end="")
                current_agent = agent_name
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
```

Without `subgraphs=True`, tokens from the inner `weather_agent` never surface on the parent stream. Passing `name=` automatically populates `metadata["lc_agent_name"]`.

## Wrapping up

In this article, we walked through five practical LangChain streaming scenarios: separating reasoning tokens with `content_blocks`, reading validated structured output from `values`, tracking tool call chunks and completed messages, pausing for HITL approvals via `__interrupt__`, and distinguishing sub-agents with `lc_agent_name`.

In the final article of the series, we go one layer deeper into LangGraph's extra modes (`checkpoints`, `tasks`, `debug`), the `nostream` tag, streaming from non-LangChain LLMs, Python < 3.11 async caveats, and Deep Agents subagent lifecycle tracking. See you in the next article.

## Sources

The APIs described here may change across releases. It is a good habit to verify details for your installed version against the official documentation.

- [LangChain – Streaming (Common Patterns)](https://docs.langchain.com/oss/python/langchain/streaming#common-patterns) – reasoning, structured output, tool calls, HITL, and sub-agent examples
- [LangChain – Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) – batched and `per_call` interrupt modes
- [LangChain – Standard Content Blocks](https://docs.langchain.com/oss/python/langchain/messages#standard-content-blocks) – provider-agnostic content blocks
