# 1. Getting Started

This section guides you through setting up your environment and running your first ADK agent.

### 1.1. Installation

ADK is a Python library that can be installed using `pip`. It is highly recommended to use a virtual environment to manage your project's dependencies.

**1. Create and Activate a Virtual Environment:**

```bash
# Create a virtual environment
python -m venv .venv

# Activate the environment (macOS/Linux)
source .venv/bin/activate

# Activate the environment (Windows CMD)
.venv\Scripts\activate.bat

# Activate the environment (Windows PowerShell)
.venv\Scripts\Activate.ps1
```

**2. Install the ADK Package:**

```bash
pip install google-adk
```

To verify that the installation was successful, you can run the following command:

```bash
pip show google-adk
```

### 1.2. Quickstart: Your First Agent

This quickstart demonstrates how to create a simple agent with multiple tools and run it locally.

**1. Project Structure:**

Create the following folder structure for your agent:

```
parent_folder/
└── multi_tool_agent/
    ├── __init__.py
    ├── agent.py
    └── .env
```

**2. Create the `__init__.py` file:**

This file makes the `multi_tool_agent` directory a Python package.

```python
# multi_tool_agent/__init__.py
from . import agent
```

**3. Create the `agent.py` file:**

This file defines the agent's logic and tools. In this example, we'll create an agent that can get the weather and the current time for a given city.

```python
# multi_tool_agent/agent.py
import datetime
from zoneinfo import ZoneInfo
from google.adk.agents import Agent

def get_weather(city: str) -> dict:
    """Retrieves the current weather report for a specified city."""
    if city.lower() == "new york":
        return {
            "status": "success",
            "report": "The weather in New York is sunny with a temperature of 25 degrees Celsius (77 degrees Fahrenheit).",
        }
    else:
        return {
            "status": "error",
            "error_message": f"Weather information for '{city}' is not available.",
        }

def get_current_time(city: str) -> dict:
    """Returns the current time in a specified city."""
    if city.lower() == "new york":
        tz_identifier = "America/New_York"
    else:
        return {
            "status": "error",
            "error_message": f"Sorry, I don't have timezone information for {city}.",
        }

    tz = ZoneInfo(tz_identifier)
    now = datetime.datetime.now(tz)
    report = f'The current time in {city} is {now.strftime("%Y-%m-%d %H:%M:%S %Z%z")}'
    return {"status": "success", "report": report}

root_agent = Agent(
    name="weather_time_agent",
    model="gemini-2.0-flash",
    description="Agent to answer questions about the time and weather in a city.",
    instruction="You are a helpful agent who can answer user questions about the time and weather in a city.",
    tools=[get_weather, get_current_time],
)
```

**4. Set Up the Model:**

Your agent needs an API key to communicate with the underlying Large Language Model (LLM).

*   Get an API key from [Google AI Studio](https://aistudio.google.com/apikey).
*   Create a `.env` file in the `multi_tool_agent` directory and add your API key:

```
# multi_tool_agent/.env
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_API_KEY_HERE
```

**5. Run Your Agent:**

Navigate to the parent directory of your agent project and use the `adk` command-line tool to run your agent.

*   **Run with the Dev UI:**

    ```bash
    adk web
    ```

    This will start a web server (usually at `http://localhost:8000`) where you can interact with your agent in a chat interface.

*   **Run in the Terminal:**

    ```bash
    adk run multi_tool_agent
    ```

    This will allow you to chat with your agent directly in the terminal.

### 1.3. Quickstart (Streaming)

ADK also supports real-time, bidirectional communication with your agents using streaming. This is particularly useful for voice and video interactions.

**1. Project Structure:**

```
adk-streaming/
└── app/
    ├── .env
    └── google_search_agent/
        ├── __init__.py
        └── agent.py
```

**2. Create the `agent.py` file:**

This agent will use the built-in `google_search` tool.

```python
# app/google_search_agent/agent.py
from google.adk.agents import Agent
from google.adk.tools import google_search

root_agent = Agent(
    name="basic_search_agent",
    model="gemini-2.0-flash-live-001",  # Use a model that supports the Live API
    description="Agent to answer questions using Google Search.",
    instruction="You are an expert researcher. You always stick to the facts.",
    tools=[google_search],
)
```

**3. Set Up the Platform:**

Follow the same steps as in the previous quickstart to set up your `.env` file with a Google AI Studio API key.

**4. Run the Streaming Agent:**

Navigate to the `app` directory and run the `adk web` command.

```bash
cd app
export SSL_CERT_FILE=$(python -m certifi)  # Required for voice/video
adk web
```

You can now interact with your agent using text, voice, and video in the Dev UI.
