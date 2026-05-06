# Common Pitfalls for LangGraph Beginners

This guide covers advanced logic and architectural issues that often trip up developers when building agents with LangGraph.

---

## 1. State Mutation: The "In-Place" Trap

### The Problem
Modifying the `state` dictionary directly inside a node without returning it, or failing to realize that LangGraph merges updates.

```python
# PITFALL: Modifying and not returning
def my_node(state):
    state["count"] += 1
    # Missing: return state
```

### The Concept
In LangGraph, nodes should generally be **pure functions**. You receive a state, and you return the **updates** to that state. 

### The Solution
Always return the modified state or a dictionary of keys you want to update.
```python
def my_node(state):
    return {"count": state["count"] + 1}
```

---

## 2. Infinite Loops in Conditional Edges

### The Problem
A graph that runs forever because the conditional edge never hits the "END" node.

```python
# PITFALL: The condition never changes
def should_continue(state):
    if state["results"] == []: # If LLM keeps failing to find results
        return "search" # It loops back to search forever
    return END
```

### The Concept
If a node fails to satisfy the condition to exit, you must have a "circuit breaker."

### The Solution: Max Iterations
Always track an `iteration_count` in your state and force an exit after a certain number of tries.
```python
def should_continue(state):
    if state["iterations"] > 5:
        return END # Circuit breaker
    if state["funny_flag"] == "funny":
        return END
    return "generate"
```

---

## 3. The "Recursion Limit" Error

### The Problem
`GraphRecursionError: Recursion limit of 25 reached.`

### The Concept
By default, LangGraph stops any graph that takes more than 25 steps to prevent runaway costs/loops.

### The Solution
If your logic requires more steps, increase the limit when you `invoke` or `stream`.
```python
# Increase limit to 100 steps
graph.invoke(initial_state, config={"recursion_limit": 100})
```

---

## 4. Environment Variables & Secret Management

### The Problem
Hardcoding API keys in the code or failing to load them in a Jupyter environment.

### The Concept
Hardcoded keys are a security risk. LangChain/OpenRouter expect keys in the environment.

### The Solution
Use a `.env` file and `python-dotenv`.
```python
import os
from dotenv import load_dotenv

load_dotenv() # Loads variables from .env into os.environ
api_key = os.getenv("OPENROUTER_API_KEY")
```

---

## 5. Model Temperature: Logic vs. Creativity

### The Problem
The agent's logic is inconsistent or it ignores the "structured output" schema.

### The Concept
*   **Temperature 0.0**: Best for logic, coding, and structured output. The model is deterministic.
*   **Temperature 0.7+**: Best for creative writing and brainstorming.

### The Solution
When building a Generator-Evaluator graph, use **Temperature 0.0** for the **Evaluator** to ensure strict schema compliance.

---

## 6. Streaming vs. Invoking

### The Problem
The user sees nothing for 30 seconds, then a giant block of text appears.

### The Concept
`invoke()` waits for the entire graph to finish. `stream()` allows you to see what is happening node-by-node.

### The Solution: Use `stream` for Debugging
```python
for chunk in graph.stream(inputs, stream_mode="updates"):
    # This shows you which node just finished and what it changed
    print(chunk) 
```

---

## Summary Checklist
1.  [ ] Did I add a `max_iterations` counter to my state?
2.  [ ] Did I return the updated state from every node?
3.  [ ] Is my temperature set to 0.0 for logical nodes?
4.  [ ] Did I check the recursion limit?
