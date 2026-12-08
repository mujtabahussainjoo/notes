import pypandoc

md = r'''# LangGraph Components – Simple Python Examples

This guide provides short, isolated examples of the main LangGraph components used when developing AI agents.

## Installation

```bash
pip install langgraph langchain-openai
```

> These are learning snippets. Some examples require additional graph setup or state schemas when combined into a complete application.

## 1. State – Shared Data

State stores information that nodes can read and update.

```python
from typing import TypedDict

class AgentState(TypedDict):
    question: str
    answer: str

state = {
    "question": "What is RAG?",
    "answer": ""
}

print(state["question"])
```

## 2. Node – A Function That Performs a Task

A node receives the current state and returns updates.

```python
def process_node(state):
    return {
        "answer": f"Answering: {state['question']}"
    }
```

## 3. Edge – Connects Two Nodes

Edges define the execution flow between nodes.

```python
from langgraph.graph import StateGraph, START, END

builder = StateGraph(AgentState)

builder.add_node("process", process_node)

builder.add_edge(START, "process")
builder.add_edge("process", END)
```

Execution flow: `START → process → END`.

## 4. Conditional Edge – Dynamic Routing

A conditional edge decides which node should execute next.

```python
def router(state):
    if "price" in state["question"].lower():
        return "pricing"
    return "general"

builder.add_conditional_edges(
    "process",
    router,
    {
        "pricing": "pricing_node",
        "general": "general_node"
    }
)
```

The destination nodes (`pricing_node` and `general_node`) must also be registered in the graph.

## 5. START and END – Graph Entry and Exit

```python
builder.add_edge(START, "process")
builder.add_edge("process", END)
```

- `START`: Entry point of the graph.
- `END`: Terminates graph execution.

## 6. Checkpointer – Save Execution State

A checkpointer saves graph state at checkpoints. The same `thread_id` can be used to continue a conversation.

```python
from langgraph.checkpoint.memory import InMemorySaver

checkpointer = InMemorySaver()

app = builder.compile(checkpointer=checkpointer)

config = {
    "configurable": {
        "thread_id": "user_123"
    }
}

result = app.invoke(
    {"question": "What is RAG?", "answer": ""},
    config=config
)
```

## 7. Store – Long-Term Memory

A Store can retain information across separate conversations or graph runs.

```python
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

# Save user information
store.put(
    ("users", "123"),
    "preferences",
    {"language": "English"}
)

# Retrieve information
result = store.get(
    ("users", "123"),
    "preferences"
)

print(result.value)
```

## 8. Tools – Allow Agents to Perform Actions

Tools let agents interact with external functionality, APIs, or services.

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get weather for a city."""
    return f"Weather in {city} is sunny."
```

## 9. ToolNode – Execute Tool Calls

`ToolNode` executes tool calls requested by an LLM.

```python
from langgraph.prebuilt import ToolNode

tools = [get_weather]

tool_node = ToolNode(tools)
```

## 10. MessagesState – Manage Conversation Messages

`MessagesState` is a predefined state structure for message-based agents.

```python
from langgraph.graph import MessagesState

def chatbot(state: MessagesState):
    return {
        "messages": [
            {"role": "assistant", "content": "Hello!"}
        ]
    }
```

## 11. Reducer – Merge State Updates

Reducers control how new values are combined with existing state.

```python
from typing import Annotated
from operator import add
from typing_extensions import TypedDict

class AgentState(TypedDict):
    messages: Annotated[list, add]

# Existing: ["Hello"]
# New update: ["How are you?"]
# Result: ["Hello", "How are you?"]
```

## 12. Command – Update State and Route Together

`Command` can update state and choose the next node in one return value.

```python
from langgraph.types import Command

def process(state):
    return Command(
        update={"answer": "Need human approval"},
        goto="approval"
    )
```

## 13. Send – Dynamic Parallel Execution

`Send` can create multiple tasks dynamically, such as parallel research tasks.

```python
from langgraph.types import Send

def distribute(state):
    return [
        Send("research", {"topic": topic})
        for topic in state["topics"]
    ]
```

## 14. Subgraphs – A Graph Inside Another Graph

A compiled graph can be registered as a node in a parent graph.

```python
from langgraph.graph import StateGraph, START, END

child = StateGraph(AgentState)
child.add_node("process", process_node)
child.add_edge(START, "process")
child.add_edge("process", END)

child_app = child.compile()

# Register the compiled graph as a node
builder.add_node("research_agent", child_app)
```

## 15. Interrupt – Human Approval

An interrupt pauses graph execution until the workflow is resumed with a human response. A checkpointer is required.

```python
from langgraph.types import interrupt

def approval_node(state):
    approved = interrupt("Approve this action?")

    return {
        "answer": "Approved" if approved else "Rejected"
    }
```

## 16. Streaming – Get Intermediate Updates

Streaming lets an application receive updates while the graph is running.

```python
for chunk in app.stream(
    {"question": "What is RAG?", "answer": ""},
    stream_mode="updates"
):
    print(chunk)
```

## 17. Retry Policy – Retry Failed Nodes

A retry policy can retry a node when execution fails, subject to the configured policy.

```python
from langgraph.types import RetryPolicy

builder.add_node(
    "process",
    process_node,
    retry_policy=RetryPolicy(max_attempts=3)
)
```

## 18. Timeout – Limit Node Execution Time

A timeout policy limits how long a node can run.

```python
from langgraph.types import TimeoutPolicy

builder.add_node(
    "process",
    process_node,
    timeout=TimeoutPolicy(run_timeout=10)
)
```

## Quick Revision Sheet

| Component | Remember It As |
|---|---|
| State | Shared data |
| Node | Function / Task |
| Edge | Connection |
| Conditional Edge | Decision / Routing |
| START | Entry |
| END | Exit |
| Checkpointer | Save execution state |
| Store | Long-term memory |
| Tools | External actions |
| ToolNode | Execute tools |
| MessagesState | Conversation messages |
| Reducer | Merge updates |
| Command | Update + Routing |
| Send | Parallel tasks |
| Subgraph | Graph inside a graph |
| Interrupt | Human approval |
| Streaming | Live updates |
| Retry Policy | Retry failures |
| Timeout | Execution time limit |

## Recommended Learning Order

1. State
2. Nodes
3. Edges
4. Conditional Routing
5. Tools
6. ToolNode
7. Checkpointer
8. Store
9. Interrupts
10. Subgraphs
11. Send
12. Streaming

## Important Notes

- These are isolated learning snippets, not one executable application.
- Some snippets require additional graph setup, node registration, or state schemas when combined.
- `InMemorySaver` and `InMemoryStore` are useful for learning and testing. Use durable persistence for production workloads.
- For production agents, also plan for authentication, authorization, error handling, observability, and safe tool execution.
'''

output_path = "/mnt/data/langgraph-components-simple-examples.md"
pypandoc.convert_text(md, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
