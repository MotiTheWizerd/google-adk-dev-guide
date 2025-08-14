## 7. Tools

Tools are essential for extending the capabilities of your agents beyond their core reasoning and language generation abilities. ADK provides a rich ecosystem of tools that allow your agents to interact with the outside world, perform calculations, access external data, and more.

### 7.1. Function Tools

You can create custom tools by simply writing Python functions and adding them to your agent's `tools` list. The ADK will automatically wrap these functions into `FunctionTool` instances.

**Key Considerations for Function Tools:**

*   **Function Signature:** Use clear and descriptive function and parameter names, and provide type hints for all parameters.
*   **Docstrings:** The docstring of your function is used as the tool's description, so it should clearly explain the tool's purpose, parameters, and return value.
*   **Return Type:** The preferred return type is a dictionary, which allows you to provide structured information back to the agent.

### 7.2. Built-in Tools

ADK provides several built-in tools for common tasks:

*   **`google_search`**: Allows the agent to perform Google searches.
*   **`built_in_code_execution`**: Enables the agent to execute Python code.
*   **`VertexAiSearchTool`**: Lets the agent search across your private data stores in Vertex AI Search.
*   **`BigQueryToolset`**: Provides a set of tools for interacting with BigQuery.

### 7.3. Third-Party Tools

ADK supports seamless integration with popular third-party libraries like LangChain and CrewAI.

*   **LangChain Tools:** Use the `LangchainTool` wrapper to integrate any LangChain tool into your ADK agent.
*   **CrewAI Tools:** Use the `CrewaiTool` wrapper to use CrewAI tools with your ADK agents.

### 7.4. Google Cloud Tools

ADK offers a suite of tools for integrating with Google Cloud services:

*   **Apigee API Hub Tools:** The `ApiHubToolset` allows you to turn any API documented in Apigee API Hub into a callable tool for your agent.
*   **Application Integration Tools:** The `ApplicationIntegrationToolset` enables your agents to connect to enterprise applications and automate workflows using Integration Connectors and Application Integration.
*   **Toolbox Tools for Databases:** Integrate with databases like Spanner, AlloyDB, and Postgres using the MCP Toolbox for Databases.

### 7.5. MCP Tools

The **Model Context Protocol (MCP)** is an open standard for communication between LLMs and external systems. ADK provides the `MCPToolset` to integrate with any MCP-compliant server, allowing your agents to use tools from a wide range of external services.

### 7.6. OpenAPI Tools

You can automatically generate tools from an OpenAPI (v3.x) specification using the `OpenAPIToolset`. This is a powerful feature that allows you to quickly create tools for any REST API that has an OpenAPI definition.

### 7.7. Authentication

ADK provides a comprehensive framework for handling authentication with external tools and services.

**Core Concepts:**

*   **`AuthScheme`**: Defines how an API expects authentication credentials (e.g., API Key, OAuth 2.0).
*   **`AuthCredential`**: Holds the initial information needed to start the authentication process (e.g., client ID/secret, API key).

ADK supports various authentication flows, including API keys, OAuth 2.0, OpenID Connect, and Google Cloud Service Accounts. For interactive flows like OAuth 2.0, the ADK will automatically handle the process of redirecting the user for consent and exchanging the authorization code for an access token.
