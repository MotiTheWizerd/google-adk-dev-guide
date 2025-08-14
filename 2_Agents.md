## 2. Core Concepts: Agents

In ADK, an Agent is a self-contained execution unit that can perform tasks, interact with users, and use tools. There are two main categories of agents: LLM Agents and Workflow Agents.

### 2.1. LLM Agents (`LlmAgent`)

LLM Agents are the "thinking" part of your application. They use a Large Language Model (LLM) to reason, make decisions, and generate responses.

**Key Parameters:**

*   `name` (str): A unique identifier for the agent.
*   `model` (str): The LLM to use (e.g., `"gemini-2.0-flash"`).
*   `description` (str): A summary of the agent's capabilities, used by other agents for routing.
*   `instruction` (str): Detailed instructions that guide the agent's behavior, persona, and tool usage.
*   `tools` (list): A list of functions or `BaseTool` instances that the agent can use.

**Example: A Simple Capital City Agent**

```python
from google.adk.agents import LlmAgent

def get_capital_city(country: str) -> str:
    """Retrieves the capital city for a given country."""
    capitals = {"france": "Paris", "japan": "Tokyo", "canada": "Ottawa"}
    return capitals.get(country.lower(), f"Sorry, I don't know the capital of {country}.")

capital_agent = LlmAgent(
    model="gemini-2.0-flash",
    name="capital_agent",
    description="Answers user questions about the capital city of a given country.",
    instruction="""You are an agent that provides the capital city of a country.
When a user asks for the capital of a country:
1. Identify the country name from the user's query.
2. Use the `get_capital_city` tool to find the capital.
3. Respond clearly to the user, stating the capital city.""",
    tools=[get_capital_city]
)
```

### 2.2. Workflow Agents

Workflow Agents are used to orchestrate the execution of other agents in a predefined, deterministic pattern. They do not use an LLM for orchestration, which makes their behavior predictable.

There are three types of Workflow Agents:

*   **`SequentialAgent`**: Executes sub-agents one after another, in sequence.
*   **`LoopAgent`**: Repeatedly executes its sub-agents until a specific termination condition is met.
*   **`ParallelAgent`**: Executes multiple sub-agents in parallel.

Workflow agents are essential for building complex, structured processes where you need to combine the intelligence of LLM Agents with predictable control flow.
