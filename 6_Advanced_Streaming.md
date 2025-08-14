## 6. Advanced Streaming (Voice and Video)

The ADK excels at creating dynamic, real-time conversational agents through its advanced streaming capabilities. This section covers how to leverage bidirectional streaming for voice and video interactions.

### 6.1. Bidirectional Streaming

Bidirectional streaming (or bidi-streaming) allows for simultaneous, two-way communication between the user and the agent. This is a significant step up from traditional request-response models, as it enables more natural and fluid conversations.

**Key Characteristics:**

*   **Two-way Communication:** Both the user and the agent can send and receive data at the same time.
*   **Responsive Interruption:** Users can interrupt the agent mid-response, just like in a human conversation.
*   **Multimodal Support:** Seamlessly handle text, audio, and video inputs in the same stream.

### 6.2. Streaming Tools

Streaming tools are `async` functions that can stream intermediate results back to the agent, allowing the agent to react to events as they happen.

**Requirements for a Streaming Tool:**

1.  It must be an `async` Python function.
2.  It must have a return type of `AsyncGenerator`.

**Example: A Stock Price Monitor**

This tool mocks a stream of stock price alerts.

```python
import asyncio
from typing import AsyncGenerator

async def monitor_stock_price(stock_symbol: str) -> AsyncGenerator[str, None]:
    """Monitors the price for the given stock_symbol in a continuous stream."""
    yield f"Starting to monitor stock price for {stock_symbol}."
    for i in range(5):
        await asyncio.sleep(2)
        price = 300 + i * 10
        yield f"Price alert for {stock_symbol}: ${price}"
```

**Example: A Video Stream Monitor**

For video streaming, you need to define a tool that takes `input_stream: LiveRequestQueue` as a parameter. The ADK will automatically pass the video stream to this tool.

```python
from google.adk.agents import LiveRequestQueue
from typing import AsyncGenerator

async def monitor_video_stream(
    input_stream: LiveRequestQueue,
) -> AsyncGenerator[str, None]:
    """Monitors the video stream for the number of people."""
    # In a real implementation, you would process the video frames from the input_stream
    # and yield results.
    yield "Video monitoring started."
    await asyncio.sleep(5)
    yield "Detected 2 people in the video stream."
```

### 6.3. Configuring Streaming Behavior

You can configure the behavior of your streaming agents using the `RunConfig` class, which we discussed in a previous section. For streaming, the most important parameters are:

*   `streaming_mode`: Set to `StreamingMode.SSE` or `StreamingMode.BIDI`.
*   `speech_config`: To configure the voice and language for speech synthesis.
*   `response_modalities`: To specify the desired output, such as `["AUDIO", "TEXT"]`.

By combining streaming tools with the appropriate runtime configuration, you can build powerful, interactive agents that can handle real-time voice and video communication.
