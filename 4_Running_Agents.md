## 4. Running Agents and Runtime Configuration

The ADK provides a `Runner` class to execute your agents and a `RunConfig` class to customize their runtime behavior for each execution.

### 4.1. The Runner

The `Runner` is the main entry point for executing an agent. It orchestrates the interaction between the agent, the `SessionService`, and the `MemoryService`. You provide these services to the `Runner` when you initialize it.

The primary methods for the `Runner` are `run` and `run_async`, which take the user's message and the session details to start or continue a conversation.

### 4.2. Runtime Configuration (`RunConfig`)

The `RunConfig` class allows you to define runtime behavior and options for a specific agent run. This is useful for controlling features like streaming, speech, and resource limits on a per-call basis.

**Key `RunConfig` Parameters:**

*   `streaming_mode`: Sets the streaming behavior.
    *   `StreamingMode.NONE`: Default, no streaming.
    *   `StreamingMode.SSE`: Server-Sent Events for one-way streaming.
    *   `StreamingMode.BIDI`: Bidirectional streaming for real-time interaction.
*   `speech_config`: Configures speech synthesis, including the voice and language.
*   `response_modalities`: A list of desired output types, such as `["TEXT", "AUDIO"]`.
*   `save_input_blobs_as_artifacts`: If `True`, saves input files (e.g., uploaded images) as artifacts for debugging.
*   `max_llm_calls`: Sets a limit on the number of LLM calls per run to prevent excessive usage.
*   `support_cfc`: (Experimental) Enables Compositional Function Calling, which requires `streaming_mode=StreamingMode.SSE`.

**Example: Basic Runtime Configuration**

This example creates a non-streaming agent with a limit of 100 LLM calls.

```python
from google.adk.agents import RunConfig, StreamingMode

config = RunConfig(
    streaming_mode=StreamingMode.NONE,
    max_llm_calls=100
)
```

**Example: Enabling Speech Support**

This more advanced example configures an agent for voice interaction with both audio and text responses.

```python
from google.adk.agents import RunConfig, StreamingMode
from google.genai import types

speech_config = RunConfig(
    speech_config=types.SpeechConfig(
        language_code="en-US",
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(
                voice_name="Kore"
            )
        ),
    ),
    response_modalities=["AUDIO", "TEXT"],
    save_input_blobs_as_artifacts=True,
    streaming_mode=StreamingMode.SSE,
    max_llm_calls=1000,
)
```
