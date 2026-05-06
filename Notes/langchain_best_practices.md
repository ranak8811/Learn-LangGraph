# LangChain & LangGraph Best Practices: Avoiding Common Errors

This guide explains how to handle LLM inputs and outputs correctly to avoid the three most common errors in LangChain development: **Template Injection Errors**, **Object Handling Errors**, and **Structured Output Validation Errors**.

---

## 1. Python F-Strings vs. LangChain Template Variables

### The Mistake
Using a Python `f-string` to inject data into a prompt *before* passing it to LangChain.

```python
# WRONG: The joke is injected by Python first.
# If joke contains '{' or '}', LangChain will crash.
joke = "A joke with {braces}" 
prompt = ChatPromptTemplate.from_messages([
    ("user", f"Evaluate this: {joke}") 
])
```

### The Concept
LangChain's `ChatPromptTemplate` is itself a template engine. It looks for `{variable}` patterns. If you use a Python f-string, you are performing "Double Templating." If the data you inject contains curly braces (common in code or metadata), LangChain tries to parse those braces as variables and fails.

### The Correct Way (Step-by-Step)
1.  Define the prompt with a placeholder `{name}`.
2.  Do **not** use the `f` prefix on the string.
3.  Pass the variables during the `.invoke()` call.

```python
# CORRECT: Define a template, then fill it.
prompt = ChatPromptTemplate.from_messages([
    ("user", "Evaluate this joke: {joke}")
])

# LangChain safely handles the injection here
chain = prompt | llm 
response = chain.invoke({"joke": "Your joke text here"})
```

---

## 2. AIMessage Objects vs. String Content

### The Mistake
Passing a full `AIMessage` object into a text-based prompt or storing it where a string is expected.

```python
response = llm.invoke("Tell a joke")
state['joke'] = response # Storing the whole object

# Later...
f"The joke was: {state['joke']}" 
# Result: "The joke was: AIMessage(content='...', additional_kwargs={...})"
```

### The Concept
An `llm.invoke()` returns an `AIMessage` object, which contains the text **plus** metadata (tokens, model name, etc.). When you turn this object into a string (via an f-string), it includes all that metadata, which is full of curly braces—triggering the "Invalid format specifier" error mentioned above.

### The Correct Way
Always extract the `.content` as soon as possible.

```python
response = llm.invoke("Tell a joke")
# Only store the text
state['joke'] = response.content 
```

---

## 3. Mastering `with_structured_output`

### The Mistake
Using a "conversational" prompt while asking for structured data.

```python
# WRONG: Mixing text instructions with a JSON schema
prompt = "Evaluate the joke. Tell me if it is 'funny' and give feedback."
llm_with_schema = llm.with_structured_output(llm_schema)
```

### The Concept
`with_structured_output` works by telling the LLM (behind the scenes) to use a specific **Tool** or **JSON Mode**. If your prompt asks the model to "tell me" or "respond with...", the model gets conflicted: "Should I talk to the user or should I fill the JSON form?"

### The "Gold Standard" Example
Follow these steps to ensure `ValidationError` never happens:

#### Step A: Define a tight Schema
Use descriptions to guide the model.

```python
from pydantic import BaseModel, Field
from typing import Literal

class EvaluationSchema(BaseModel):
    """Schema for joke evaluation."""
    is_funny: bool = Field(description="True if the joke is humorous, False otherwise.")
    feedback: str = Field(description="A short, one-sentence critique.")
```

#### Step B: Write a "System-Heavy" Prompt
Use the **System Message** for the "how" (rules) and the **User Message** for the "what" (data).

```python
# 1. Initialize the modern structured LLM
structured_llm = llm.with_structured_output(EvaluationSchema)

# 2. Build the prompt
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a professional critic. Output ONLY valid JSON matching the schema."),
    ("user", "Evaluate the following joke:\n\n{joke}") # Clean and simple
])

# 3. Create the chain
evaluation_chain = prompt | structured_llm

# 4. Invoke
result = evaluation_chain.invoke({"joke": state["joke"]})
print(result.is_funny) # Accessing attributes directly!
```

---

## 4. Why Model Selection Matters

If you follow all the steps above and still get `ValidationError`, it is almost certainly a **Model Limitation**.

*   **Premium Models (GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro)**: These are highly reliable with `with_structured_output`.
*   **Small/Free Models**: They often ignore the "Tool Calling" instructions and just output plain text, which causes the JSON parser to crash.

**Pro-Tip**: If a free model is failing, try adding `method="json_mode"` to the `with_structured_output` call, but ensure your system prompt explicitly says "You must respond with JSON."
