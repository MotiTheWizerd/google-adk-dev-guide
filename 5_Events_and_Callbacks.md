## 5. Events and Callbacks

Events and callbacks are fundamental to the ADK, providing the mechanisms to observe, customize, and control agent behavior at a granular level.

### 5.1. Events: The Flow of Information

An **Event** is an immutable record of every significant occurrence during an agent's lifecycle. This includes user input, agent responses, tool calls, state changes, and errors. By monitoring the stream of events from the `Runner`, you can get a complete picture of the agent's execution.

**Key Attributes of an Event:**

*   `author`: Who generated the event (e.g., `"user"`, `"MyAgent"`).
*   `content`: The payload of the event, which can be text, a tool call, or a tool result.
*   `actions`: A set of actions to be performed, such as updating the state (`state_delta`) or transferring control to another agent.
*   `partial`: A boolean indicating if this is a partial event in a stream.
*   `is_final_response()`: A helper method to determine if the event is a complete, user-facing response.

**Common Event Patterns:**

*   **User Input:** An event with `author="user"` and text content.
*   **Agent Text Response:** An event with `author="AgentName"`, text content, and `is_final_response()=True`.
*   **Tool Call Request:** An event containing a `function_call` in its `content`.
*   **Tool Result:** An event containing a `function_response` in its `content`.

### 5.2. Callbacks: Intercepting and Customizing Behavior

**Callbacks** are functions that you can register with an agent to be executed at specific points in its lifecycle. This allows you to hook into the agent's execution process to add custom logic, enforce guardrails, or modify behavior without changing the core framework.

**Types of Callbacks:**

ADK provides callbacks for various stages of the agent's execution:

*   `before_agent_call` and `after_agent_call`
*   `before_model_callback` and `after_model_callback`
*   `before_tool_callback` and `after_tool_callback`

**The Callback Mechanism:**

When you register a callback, the ADK framework will call your function at the appropriate time, passing in a `CallbackContext` or `ToolContext` object. This context object provides access to the current state of the agent's execution.

The return value of your callback can be used to control the agent's flow:

*   **Return `None`:** Allows the default behavior to proceed.
*   **Return a specific object:** Overrides the default behavior. For example, returning an `LlmResponse` from a `before_model_callback` will skip the actual call to the LLM and use your response instead.

**Example: A Simple Guardrail**

This example uses a `before_model_callback` to inspect the user's message and block the LLM call if it contains a specific keyword.

```python
from google.adk.agents import LlmAgent, CallbackContext
from google.adk.models import LlmResponse, LlmRequest
from typing import Optional
from google.genai import types

def simple_guardrail(
    callback_context: CallbackContext, llm_request: LlmRequest
) -> Optional[LlmResponse]:
    """Blocks the LLM call if the user's message contains 'BLOCK'."""
    last_user_message = ""
    if llm_request.contents and llm_request.contents[-1].role == 'user':
        if llm_request.contents[-1].parts:
            last_user_message = llm_request.contents[-1].parts[0].text

    if "BLOCK" in last_user_message.upper():
        print("[Callback] 'BLOCK' keyword found. Skipping LLM call.")
        return LlmResponse(
            content=types.Content(
                role="model",
                parts=[types.Part(text="LLM call was blocked by the guardrail.")],
            )
        )
    return None  # Allow the call to proceed

my_agent = LlmAgent(
    name="GuardrailAgent",
    model="gemini-2.0-flash",
    instruction="Be helpful.",
    before_model_callback=simple_guardrail
)
```
