## 8. Deployment

Once you have developed your agent, the ADK provides several options for deploying it to a production environment. This section covers the main deployment targets: Vertex AI Agent Engine, Google Cloud Run, and Google Kubernetes Engine (GKE).

### 8.1. Deploying to Vertex AI Agent Engine

**Vertex AI Agent Engine** is a fully managed service that simplifies the deployment, management, and scaling of your AI agents. It handles the underlying infrastructure, allowing you to focus on building intelligent and impactful applications.

**Key Features:**

*   **Managed Infrastructure:** Agent Engine takes care of the infrastructure, so you don't have to worry about servers, scaling, or maintenance.
*   **Persistent Sessions:** When an agent is deployed to Agent Engine, it automatically uses the `VertexAiSessionService` for persistent, multi-turn conversational memory.
*   **Easy Deployment:** You can deploy your agent with just a few lines of Python code using the Vertex AI SDK.

**Deployment Steps:**

1.  **Install the Vertex AI SDK:**
    ```bash
    pip install "google-cloud-aiplatform[adk,agent_engines]" cloudpickle
    ```
2.  **Initialize Vertex AI:**
    ```python
    import vertexai

    vertexai.init(project="your-project-id", location="us-central1", staging_bucket="gs://your-bucket")
    ```
3.  **Wrap your agent with `AdkApp`:**
    ```python
    from vertexai.preview import reasoning_engines

    app = reasoning_engines.AdkApp(agent=root_agent)
    ```
4.  **Deploy the agent:**
    ```python
    from vertexai import agent_engines

    remote_app = agent_engines.create(agent_engine=app)
    ```

### 8.2. Deploying to Google Cloud Run

**Google Cloud Run** is a fully managed platform that allows you to run containerized applications. You can deploy your ADK agent to Cloud Run using either the `adk` CLI or the `gcloud` CLI.

**Using the `adk` CLI (Recommended for Python):**

The `adk deploy cloud_run` command simplifies the deployment process by handling the containerization and deployment for you.

```bash
adk deploy cloud_run \
    --project="your-project-id" \
    --region="us-central1" \
    ./path/to/your/agent
```

**Using the `gcloud` CLI:**

For more control, you can use the standard `gcloud run deploy` command with a `Dockerfile`. This is useful if you want to embed your agent within a custom FastAPI application.

### 8.3. Deploying to Google Kubernetes Engine (GKE)

**Google Kubernetes Engine (GKE)** is a managed Kubernetes service that provides a powerful and flexible platform for deploying containerized applications. You can deploy your ADK agent to GKE either manually using Kubernetes manifests or automatically with the `adk` CLI.

**Manual Deployment:**

1.  **Create a GKE cluster.**
2.  **Build a Docker container image** of your agent application.
3.  **Push the image** to Google Artifact Registry.
4.  **Create Kubernetes manifest files** (e.g., `deployment.yaml`, `service.yaml`).
5.  **Apply the manifests** to your GKE cluster using `kubectl`.

**Automated Deployment with the `adk` CLI:**

The `adk deploy gke` command automates the entire process of building, pushing, and deploying your agent to a GKE cluster.

```bash
adk deploy gke \
    --project="your-project-id" \
    --cluster_name="your-cluster-name" \
    --region="us-central1" \
    ./path/to/your/agent
```
