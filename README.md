<p align="center">
  <img src="assets/agent.svg" width="100%" alt="Artem Kustikov — how my AI agents work: channels and a dispatcher feed an LLM agent loop (plan, act, observe) that uses MCP servers (Gmail, GitHub, Teams), A2A peer agents, RAG on docling.rs, function tools, memory, human-in-the-loop approval and Langfuse observability"/>
</p>
<p align="center">Vienna, Austria · <a href="https://azsw.dev/">azsw.dev</a> · <a href="https://azsw.dev/cv/">CV</a> · <a href="https://www.linkedin.com/in/artem-kustikov/">LinkedIn</a></p>
<p align="center"><b>Freelance software architect &amp; AI engineer</b> · open to remote projects in the DACH region and the EU</p>
<p align="center">
  <a href="https://artiz.github.io/az-creative-cv/" title="Drive: my interactive 3D CV">
    <img src="assets/drive-cv.svg" width="100%" alt="Drive: my interactive 3D CV. An 80s neon night drive through my experience, projects and skills. Take the wheel."/>
  </a>
</p>

---

## About

Hands-on software architect with 20+ years of shipping production systems end to end.
I design and build AI/LLM-powered platforms, event-driven data pipelines and full-stack products,
and I still write most of the code myself.

> Taking GenAI, streaming and platform ideas from whiteboard to governed, observable production.

## Focus

- **GenAI & agentic systems**: self-service agent platforms, LLM-as-a-Judge evaluation, Langfuse observability, MCP with OAuth2, Azure AI Foundry, AWS Bedrock.
- **Streaming & backend**: Kafka, Confluent, Flink, Quarkus, reactive Java.
- **Platform engineering**: Kubernetes, Terraform, ArgoCD, GitHub Actions with OIDC, Azure and AWS.

## Demos & Projects

| Project | What it shows |
|---|---|
| [docling.rs](https://github.com/docling-project/docling.rs) | Rust reimplementation of Docling, adopted into the official Docling project: 30+ document formats to a unified document model for RAG, up to 46x faster |
| [docling-rs-operator](https://github.com/artiz/docling-rs-operator) | Kubernetes operator in Go for the docling.rs conversion API: verified ONNX model download, API-key auth, HPA/KEDA scaling, self-healing |
| [kate-chat](https://github.com/artiz/kate-chat) | Self-hosted multi-provider LLM chat: Bedrock, OpenAI, RAG with Docling, MCP servers (incl. Gmail), Pyodide |
| [langchain-invoices-processor](https://github.com/artiz/langchain-invoices-processor) | LangGraph supervisor/worker agents reading Gmail through MCP, real human-in-the-loop via `interrupt()` and a persistent checkpointer, approvals in Telegram |
| [az-cve-tracker](https://github.com/artiz/az-cve-tracker) | Microsoft Agent Framework (.NET 10) agent that triages new CVEs against your GitHub repos via the GitHub MCP server and files issues from Telegram |
| [az-databricks-sales-forecast](https://github.com/artiz/az-databricks-sales-forecast) | End-to-end Databricks sales forecast: Auto Loader, medallion tables in Unity Catalog (bronze/silver/gold), streaming MERGE, MLflow backtests and model registry, batch scoring, AI/BI dashboard, deployed as a Databricks Asset Bundle |
| [ai-order-parser](https://github.com/artiz/ai-order-parser) | Serverless invoice parsing: SES → S3 → Lambda → Bedrock Nova, Terraform |
| [beobachter](https://github.com/artiz/beobachter) | FastAPI with async SQLAlchemy and Alembic, PostgreSQL, Redis Pub/Sub, Celery, React |

## Tech Stack

| Area | Tools |
|---|---|
| **AI / LLM** | LLM agents · Azure OpenAI · Azure AI Foundry · AWS Bedrock · LangChain · LangGraph · PydanticAI · Microsoft Agent Framework · MCP · A2A · RAG · Langfuse · LLM-as-a-Judge · LoRA · Whisper · n8n |
| **ML & Data** | Python · Rust · PyTorch · scikit-learn · ONNX Runtime · NumPy · Pandas · NLTK · ETL pipelines |
| **Web** | TypeScript · React · Next.js · Angular (NgRx, Signals) · Node.js · GraphQL · Tailwind CSS · ReactFlow · WebSockets · WebRTC |
| **Backend & Streaming** | Java · Quarkus · Spring Boot · Python · FastAPI · .NET · Rust · Go · Kafka · Flink · PostgreSQL · Redis · Cosmos DB |
| **Cloud & DevOps** | Azure · AWS · GCP · Kubernetes · Terraform · Helm · ArgoCD · GitHub Actions |

## Certifications

AWS Solutions Architect · HashiCorp Terraform Associate · Confluent Certified Developer for Apache Kafka · AWS Generative AI Applications · Microsoft AI & ML Engineering · Machine Learning & Data Analysis (MIPT / Yandex)
