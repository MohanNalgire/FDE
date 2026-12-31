# Tool Calling

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7 · Unit 1: Function calling(Tool Calling) & Tool Design](../syllabus/Phase8b.md#unit-1-function-callingtool-calling--tool-design).

Tool calling (function calling) is the contract by which an LLM requests structured actions that the application executes. It is the foundation of action-taking AI agents; connector standards such as MCP are covered separately in the MCP chapter notes.

## 1.1 Tool calling (function calling) fundamentals

### 1.1.1 What is tool calling?

**Also known as:** function calling, tool use, LLM tools · **Category:** AI and LLMs

> [!abstract] Definition
> Tool calling, also called function calling, is a capability of large language models in which the model, given descriptions of available tools, decides when a tool is needed and returns a structured request with the tool name and arguments, which the application executes before passing the result back to the model to continue its response.

On their own, language models only generate text: they cannot check live data or change anything. Tool calling connects them to the real world by requesting that an application run a function, query a database, or call an API. If a user asks "where is my order?", the model requests `get_order_status` with the order number, the application runs it, and the model answers with real data. This is the foundation of [AI Agents](AI%20Agents.md).

- **JSON-schema function calling:** the model returns a typed call; your code validates and executes it.
- **Safe read/write execution:** permission boundaries and human approval for destructive writes.
- **Tool design for agents:** narrow, idempotent, well-described tools with structured errors the model can recover from.

**Typical use cases**

1. **Data retrieval:** turn natural-language queries into API/database calls ("show me my recent orders" → `get_order_status`).
2. **Action execution:** turn requests into side-effecting calls ("schedule a meeting" → calendar API).
3. **Computation tasks:** delegate math or logic (compound interest, statistical analysis) to dedicated functions.
4. **Data processing pipelines:** chain calls (fetch → parse → transform → store).
5. **UI/UX integration:** trigger interface updates (map markers, charts) from user interactions.

### Tool schemas, typed arguments, model-chosen calls, tool results in loop

1. **The application describes tools:** name, purpose, and input schema.
2. **The user sends a message.**
3. **The model decides** whether a tool is needed (`tool_choice="auto"`).
4. **The model returns a tool call** with structured, typed arguments (tool name + arguments).
5. **The application validates and runs** the tool.
6. **The result goes back to the model** as a tool result.
7. **The model responds** or calls another tool.

> [!important] Who is in control?
> The model never runs code itself. It only *requests* a call; the application validates arguments, enforces permissions, executes the tool, and stays in control of the loop. This cycle repeats as needed for multi-step interactions.

**Example tool definition**

| Field | Example |
| --- | --- |
| **Name** | `get_order_status` |
| **Description** | Returns status and delivery date for a customer's order |
| **Inputs** | `order_id` (string, required) |
| **Output** | Status, carrier, expected delivery date |
| **Permissions** | Only orders belonging to the signed-in customer |

A tool definition needs a unique name, a clear description, and a JSON Schema for its parameters. Using `huggingface_hub.InferenceClient`, the model returns a structured `tool_calls` object that your code executes:

```python
from huggingface_hub import InferenceClient

client = InferenceClient("http://localhost:8080")  # HUGS host or an Inference Endpoints URL
messages = [
    {"role": "system", "content": "Don't make assumptions about values. Ask for clarification if needed."},
    {"role": "user", "content": "What's the weather like the next 3 days in San Francisco, CA?"},
]

tools = [{
    "type": "function",
    "function": {
        "name": "get_n_day_weather_forecast",
        "description": "Get an N-day weather forecast",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City and state, e.g. San Francisco, CA"},
                "format": {"type": "string", "enum": ["celsius", "fahrenheit"]},
                "num_days": {"type": "integer", "description": "Number of days to forecast"},
            },
            "required": ["location", "format", "num_days"],
        },
    },
}]

response = client.chat_completion(messages=messages, tools=tools, tool_choice="auto", max_tokens=500)
print(response.choices[0].message.tool_calls[0].function)
# ChatCompletionOutputFunctionDefinition(arguments={'format': 'celsius',
#   'location': 'San Francisco, CA', 'num_days': 3}, name='get_n_day_weather_forecast', ...)
```

- `tool_choice="auto"` lets the model decide whether to call a tool; you can also force a specific tool or disable calls.
- Enums, `required` fields, and `minimum`/`maximum` constraints in the schema reduce bad arguments — see [1.2.1](#121-clear-namesdescriptions-bounded-inputs-idempotent-operations).

> [!note] Related pattern: structured outputs with Pydantic
> When you need a schema-conforming JSON answer rather than a tool call, define the schema with Pydantic and pass `response_format` (covered in [Phase 8.5 · Unit 3](../syllabus/Phase8b.md#unit-3-prompting-structured-outputs--llm-apis) and [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)):
>
> ```python
> from pydantic import BaseModel, Field
> from typing import List
>
> class ParkObservation(BaseModel):
>     location: str = Field(..., description="Where the observation took place")
>     activity: str = Field(..., description="What activity was being done")
>     animals_seen: int = Field(..., description="Number of animals spotted", ge=1, le=5)
>     animals: List[str] = Field(..., description="List of animals observed")
>
> messages = [{"role": "user", "content": "I saw a puppy, a cat and a raccoon during my bike ride in the park."}]
> response_format = {"type": "json", "value": ParkObservation.model_json_schema()}
> response = client.chat_completion(messages=messages, response_format=response_format, max_tokens=500)
> # {"activity": "bike ride", "animals": ["puppy", "cat", "raccoon"], "animals_seen": 3, "location": "the park"}
> ```
>
> Pydantic models give runtime type checking, automatic validation, IDE support, and field constraints (`ge`/`le`). Use this for **typed output**, not for executing actions; use tool calling when the application must perform a side effect.

### 1.1.2 Parallel calls, error results, retry handling

- **Parallel calls:** a single model turn can return multiple `tool_calls` (e.g. look up weather for two cities at once). Dispatch independent calls in parallel, keep each call's ID, and return one tool result per ID in the next request. Execution order is not guaranteed, so never assume call N can read call N−1's result; dependent calls belong in a subsequent loop round (**chaining**, e.g. `search_products` → `create_order`).
- **Error results:** validate every call before executing it (schema, required fields, allowed arguments, authorization). Return failures as structured tool results such as `{"error": "Invalid function arguments"}` or `{"error": "Missing required parameters: ..."}` so the model can self-correct instead of crashing the loop.
- **Retry handling:** retry only **transient** failures (timeouts, 5xx, rate limits) with exponential backoff and a bounded attempt cap. Do *not* blindly retry validation or authorization errors — return the error to the model or fail the step. For writes, require **idempotency keys** (or state checks) so a retry never duplicates an effect. Enforce step, time, and cost budgets via [Agent Loop Budgets](Agent%20Loop%20Budgets.md).

**Guarded dispatcher example**

```python
import json

def get_n_day_weather_forecast(location, format, num_days):  # your implementation
    return {"location": location, "format": format, "num_days": num_days, "temperature": 70}

def handle_tool_call(tool_call):
    try:
        args = json.loads(tool_call.function.arguments) if isinstance(tool_call.function.arguments, str) else tool_call.function.arguments
        if tool_call.function.name == "get_n_day_weather_forecast":
            required = ["location", "format", "num_days"]
            if not all(k in args for k in required):
                return {"error": "Missing required parameters: " + ", ".join(k for k in required if k not in args)}
            valid_args = {k: v for k, v in args.items() if k in required}
            return get_n_day_weather_forecast(**valid_args)
        return {"error": f"Unknown tool: {tool_call.function.name}"}
    except json.JSONDecodeError:
        return {"error": "Invalid function arguments"}
    except Exception as e:
        return {"error": str(e)}
```

**Common failures and fixes**

| Failure | Typical fix |
| --- | --- |
| **Model picks the wrong tool** | Improve descriptions and reduce overlapping tools |
| **Wrong or missing arguments** | Stricter schemas and examples |
| **Repeated calls in a loop** | Step limits and better error messages |
| **Duplicate actions** | Idempotency keys and state checks |
| **Too many tools** | Group tools or route to specialised agents |

## 1.2 Tool design and safety

### 1.2.1 Clear names/descriptions, bounded inputs, idempotent operations

- **Clear names and descriptions** that tell the model when to use the tool (descriptions are part of the prompt; describe both function and parameters).
- **Small, focused tools** instead of one tool that does everything.
- **Bounded inputs:** strict JSON Schema with types, `required` fields, enums, min/max values, row caps, and allowed value lists.
- **Useful, compact outputs** without unnecessary data.
- **Helpful error messages** the model can act on (structured, recoverable errors), plus retry logic for transient failures.
- **Idempotent operations** where possible: accept an idempotency key for writes and separate read tools from write tools so retries do not duplicate effects.

### 1.2.2 Least privilege, approval gates for writes, audit logging, sandboxing

| Rule | Why |
| --- | --- |
| **Check permissions in code** | The model can be tricked by prompt injection |
| **Least privilege** | Tools only access what the current user may access |
| **Validate every argument** | Prevents malformed or malicious input |
| **Require approval for risky actions** | Payments, deletions and external messages |
| **Log every call** | For audit, debugging and evaluation |
| **Rate limit** | Prevents loops and abuse |

> [!warning] Never expose sensitive operations directly through tool calls
> Authorization belongs in server-side code, not in the tool description or prompt. Validate and sanitize every argument before execution, scope permissions to the current user, and add rate limiting and access controls around the dispatcher.

- **Approval gates for writes:** put human confirmation in front of destructive or externally visible actions (payments, deletions, emails), with approval thresholds and user/tenant-scoped checks derived from a lookup result rather than trusting a model-supplied ID.
- **Audit logging:** record who called which tool, with what arguments, result, approval, and latency — for audit, debugging, and trajectory evaluation.
- **Sandboxing:** run tool code in an isolated container or restricted process; limit filesystem access, network egress, command execution, CPU/memory, and wall-clock timeouts. Use least-privilege, short-lived credentials per caller, and never give a tool admin keys.

**Worked scenario (illustrative)**

A support assistant can look up orders, issue refunds, and update addresses. Early tests show it sometimes refunds the wrong order. The team narrows the refund tool to orders owned by the signed-in user, requires the order ID to come from a lookup result, adds human approval above a set amount, and logs every call. Errors drop sharply in evaluation.

## Checklist

- **Tools documented** with clear schemas.
- **Server-side permission checks.**
- **Approvals** for sensitive actions.
- **Logging and tracing** for every call.
- **Evaluation cases** for tool selection and [trajectory evals](Agentic%20Evaluation%20Benchmarks.md) (the steps, not just the answer).

## Key takeaways

- Tool calling lets models request actions and data through the application.
- The application runs tools and stays in control.
- Clear, focused tools improve accuracy.
- Permissions, validation, approvals, and sandboxing keep tool use safe.

## Frequently asked questions

- **What is tool calling?** A model capability to request structured actions, such as API calls, that the application executes.
- **Is tool calling the same as function calling?** Yes, the terms are used interchangeably.
- **Does the model run the tool itself?** No, the application runs the tool and returns the result.
- **How many tools can a model use?** Many, but accuracy drops with too many similar tools; group or route them.
- **How do you secure tool calling?** Check permissions in code, validate inputs, require approvals, sandbox execution, and log calls.

## Related

- [AI Agents](AI%20Agents.md)
- [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
- [MCP Tools](MCP%20Tools.md) — separate connector-standard chapter
- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)

## Sources

- [Phase 8.7 syllabus](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728)
- [Codersarts Glossary — What Is Tool Calling in AI?](https://www.codersarts.com/glossary/tool-calling)
- [Hugging Face — Function Calling (HUGS guide)](https://huggingface.co/docs/hugs/en/guides/function-calling)
