# Stock Analyst with Trained Model

A learning demo for the AI Systems Architect course and a Forward Deployed Engineer (FDE) portfolio capstone. The goal is to build an Indian equity research app that answers questions about filings and price history with verifiable evidence.

## First milestone

- Build a FastAPI endpoint for a sample stock.
- Ingest a sample earnings PDF and a course PDF with page metadata.
- Run a local Qwen model through Ollama and stream cited answers to a Jetpack Compose client.
- Record evaluation cases for a supported answer, a retrieval miss, and a question the source cannot answer.

## Research engine and model

FastAPI will connect PDF ingestion, retrieval, deterministic Python calculations, model inference, citation validation, and agent orchestration. LangGraph specialists will exchange typed results for market data, filings, and evidence review. A CrewAI lab will implement the same handoffs. MCP will expose tools and A2A will connect independently running agents.

Build a reviewed stock research dataset from permitted sources and fine-tune an open-weight model with LoRA. A separate lab will train a small model from scratch. Benchmark the base model, RAG baseline, fine-tuned model with RAG, and full agent workflow on held-out companies and later filings. Track factual accuracy, numerical correctness, citation support, uncertainty handling, latency, and cost.

## Next-trading-day forecasting for 10 stocks

Train and evaluate a forecasting model on an initial universe of 10 Indian stocks. Use a fixed cutoff after each trading session and predict the next trading session's closing price. Show a point estimate, a prediction interval, and the forecast timestamp. The stock list will be chosen before benchmarking.

- Market-data agents collect historical prices, volume, market and sector indices, and corporate actions.
- Filings and news agents collect exchange disclosures, earnings, company and sector news, and relevant Indian and global news, including macroeconomic releases and geopolitical events, from permitted online sources.
- Agents pass structured records with source URLs, publication and availability times, ticker relevance, and extracted facts. The forecasting engine deduplicates these records and uses only data available at the forecast cutoff. The research LLM explains forecasts with citations.
- Backtest with walk-forward splits and compare with a previous-close baseline and a price-only model. Report price error, directional accuracy, and interval coverage per stock. Compare results with and without news features to measure their contribution.

## Learning checklist

- [ ] 01 Python, environments, Git, secrets, and asyncio
- [ ] 02 FastAPI, Pydantic, streaming, Streamlit, and Gradio
- [ ] 03 LLM fundamentals, prompts, context, and tool calling
- [ ] 04 Embeddings, ChromaDB, FAISS, and hybrid search
- [ ] 05 LangChain, LCEL, conversational memory, and PDF RAG
- [ ] 06 LangChain agents, structured tools, and read-only SQL
- [ ] 07 LangGraph state, routing, streaming, and testing
- [ ] 08 LangGraph checkpoints, parallel workers, and human approval
- [ ] 09 LangSmith tracing, evaluations, and prompt regressions
- [ ] 10 Custom MCP tools, resources, prompts, and permissions
- [ ] 11 MCP ecosystem integrations
- [ ] 12 Agent planning, reflection, replanning, and long-term memory
- [ ] 13 CrewAI orchestration and FastMCP
- [ ] 14 Agentic RAG, Self-RAG, Corrective RAG, GraphRAG, reranking, and Ragas
- [ ] 15 n8n triggers, integrations, and retries
- [ ] 16 Defensive guardrails, document isolation, and PII redaction
- [ ] 17 Monitoring, evaluation, LoRA, and QLoRA
- [ ] 18 Docker, CI/CD, Azure pilot, and cloud deployment labs
- [ ] 19 Capstone architecture and integration
- [ ] 20 Load testing, deployment, and customer demo
- [ ] 21 DSPy and programmatic prompt optimization
- [ ] 22 Zapier and Make automation
- [ ] 23 A2A, ACP, ANP, and cross-framework communication
- [ ] 24 Generative AI security, provenance, and defensive triage
- [ ] 25 AI-assisted development with Copilot and Cursor

The FDE exercise runs from customer discovery and acceptance criteria through a deployed demo on an unfamiliar filing, a failure diagnosis, and a discussion of benchmark results.
