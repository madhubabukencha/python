# Understanding `Annotated` in LangGraph

`Annotated` lets you attach extra information to a type hint:

```python
Annotated[type, extra_info]
```

## 1. Plain Python

```python
from typing import Annotated

age: Annotated[int, "must be in years"] = 30
```

`age` is still just an `int`. Python stores the note but does nothing with it. It only matters if a library reads it and acts on it, and LangGraph does.

## 2. The problem in LangGraph

Each node returns an update to the shared state. By default, a new value **replaces** the old one.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    items: list

def node_a(state: State):
    return {"items": ["apple"]}

def node_b(state: State):
    return {"items": ["banana"]}

builder = StateGraph(State)
builder.add_node("a", node_a)
builder.add_node("b", node_b)
builder.add_edge(START, "a")
builder.add_edge("a", "b")
builder.add_edge("b", END)

print(builder.compile().invoke({"items": []}))
# {'items': ['banana']}   <- 'apple' is lost
```

## 3. The fix: `Annotated` with a reducer

Change only the state definition:

```python
from typing import Annotated, TypedDict
import operator

class State(TypedDict):
    items: Annotated[list, operator.add]

# Same graph, new output:
# {'items': ['apple', 'banana']}
```

This means: "`items` is a list, and when an update arrives, combine it using `operator.add`." That function is called a **reducer**:

```python
new_state = reducer(old_value, update)   # ["apple"] + ["banana"]
```

## 4. Your own reducer

Any function that takes the old and new values will work:

```python
def keep_max(old: int, new: int) -> int:
    return max(old, new)

class State(TypedDict):
    best_score: Annotated[int, keep_max]
```

If the score is `80` and a node returns `60`, it stays `80`.

## 5. Chat messages

```python
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]
```

`add_messages` appends new messages to the history. If a new message has the **same ID** as an existing one, it replaces that one instead of duplicating it.

## Key takeaway

Without a reducer, updates overwrite. With one, they are combined the way you specify. This matters even more when two nodes run in parallel and write to the same key: without a reducer, LangGraph raises `InvalidUpdateError`.
