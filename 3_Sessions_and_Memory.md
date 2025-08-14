## 3. Sessions & Memory

This section covers how ADK manages conversational context through sessions, state, and memory. These components are crucial for building agents that can remember information and provide personalized, context-aware responses.

### 3.1. Session: Tracking Individual Conversations

A **Session** in ADK represents a single conversation thread. It acts as a container for all the information related to that specific interaction.

**Key Properties of a Session Object:**

*   `id`: A unique identifier for the conversation.
*   `appName`: The name of the agent application.
*   `userId`: The ID of the user in the conversation.
*   `events`: A chronological history of all interactions (user messages, agent responses, tool calls) within the session.
*   `state`: A dictionary-like object for storing temporary data relevant to the current conversation.
*   `lastUpdateTime`: A timestamp of the last interaction.

**SessionService:**

You don't manage `Session` objects directly. Instead, you use a **SessionService**, which is responsible for:

*   Creating new sessions.
*   Retrieving existing sessions.
*   Appending new events to a session's history.
*   Deleting sessions.

**SessionService Implementations:**

ADK provides several `SessionService` implementations to suit different needs:

*   `InMemorySessionService`: Stores all session data in memory. It's great for development and testing but is not persistent.
*   `VertexAiSessionService`: Uses Google Cloud's Vertex AI for scalable and persistent session management.
*   `DatabaseSessionService`: Connects to a relational database (e.g., PostgreSQL, SQLite) for persistent storage that you manage.

### 3.2. State: The Session's Scratchpad

The `session.state` attribute is a key-value store that acts as a scratchpad for the agent during a conversation. It's used to store dynamic information that the agent needs to track, such as user preferences, task progress, or accumulated information.

**Key Characteristics of State:**

*   **Structure:** State is a collection of key-value pairs where keys are strings and values are serializable (strings, numbers, booleans, simple lists/dictionaries).
*   **Mutability:** The state is expected to change as the conversation progresses.
*   **Persistence:** Persistence depends on the `SessionService` being used.

**Organizing State with Prefixes:**

You can use prefixes to define the scope and persistence of your state variables:

*   **No Prefix:** Session-specific state.
*   `user:`: User-specific state, shared across all sessions for that user.
*   `app:`: Application-specific state, shared across all users and sessions.
*   `temp:`: Temporary state that is never persisted.

**Accessing State in Agent Instructions:**

You can directly inject state values into an `LlmAgent`'s instructions using `{key}` templating:

```python
from google.adk.agents import LlmAgent

story_generator = LlmAgent(
    name="StoryGenerator",
    model="gemini-2.0-flash",
    instruction="Write a short story about a cat, focusing on the theme: {topic}."
)
```

**Updating State:**

The recommended way to update state is to let the ADK framework handle it for you:

*   **`output_key`:** When defining an `LlmAgent`, you can specify an `output_key`. The agent's final text response will be automatically saved to `session.state[output_key]`.
*   **`EventActions.state_delta`:** For more complex updates, you can manually construct a `state_delta` within an `EventActions` object.
*   **`CallbackContext` or `ToolContext`:** When working within callbacks or tools, you can directly modify the `context.state` object, and the framework will handle the update.

### 3.3. Memory: Long-Term Knowledge

While `Session` and `State` are for short-term context, **Memory** provides agents with long-term knowledge that can be recalled across different conversations. This is managed by a `MemoryService`.

**MemoryService:**

A `MemoryService` is responsible for:

*   Ingesting information from completed sessions into a long-term knowledge store.
*   Searching the knowledge store to retrieve relevant information.

**MemoryService Implementations:**

*   `InMemoryMemoryService`: Stores information in memory and performs basic keyword searches. It's suitable for prototyping and testing.
*   `VertexAiMemoryBankService`: Connects to Vertex AI Memory Bank for sophisticated, persistent, and scalable memory with advanced semantic search.

**Using Memory in Your Agent:**

To use memory, you can equip your agent with the `load_memory` tool. When the agent needs to recall past information, it can use this tool to search the `MemoryService`.

**Example: Capturing and Recalling Information**

```python
import asyncio
from google.adk.agents import LlmAgent
from google.adk.sessions import InMemorySessionService
from google.adk.memory import InMemoryMemoryService
from google.adk.runners import Runner
from google.adk.tools import load_memory
from google.genai.types import Content, Part

# Agent to capture information
info_capture_agent = LlmAgent(
    model="gemini-2.0-flash",
    name="InfoCaptureAgent",
    instruction="Acknowledge the user's statement.",
)

# Agent that can use memory
memory_recall_agent = LlmAgent(
    model="gemini-2.0-flash",
    name="MemoryRecallAgent",
    instruction="Answer the user's question. Use the 'load_memory' tool if the answer might be in past conversations.",
    tools=[load_memory]
)

# Shared services
session_service = InMemorySessionService()
memory_service = InMemoryMemoryService()

async def run_memory_scenario():
    # --- Turn 1: Capture Information ---
    runner1 = Runner(
        agent=info_capture_agent,
        app_name="memory_app",
        session_service=session_service,
        memory_service=memory_service
    )
    session1 = await runner1.session_service.create_session(app_name="memory_app", user_id="user1", session_id="s1")
    await runner1.run_async(user_id="user1", session_id="s1", new_message=Content(parts=[Part(text="My favorite color is blue.")]))

    completed_session1 = await runner1.session_service.get_session(app_name="memory_app", user_id="user1", session_id="s1")
    await memory_service.add_session_to_memory(completed_session1)

    # --- Turn 2: Recall Information ---
    runner2 = Runner(
        agent=memory_recall_agent,
        app_name="memory_app",
        session_service=session_service,
        memory_service=memory_service
    )
    session2 = await runner2.session_service.create_session(app_name="memory_app", user_id="user1", session_id="s2")
    async for event in runner2.run_async(user_id="user1", session_id="s2", new_message=Content(parts=[Part(text="What is my favorite color?")])):
        if event.is_final_response():
            print(f"Agent Response: {event.content.parts[0].text}")

# To run this:
# asyncio.run(run_memory_scenario())
```
