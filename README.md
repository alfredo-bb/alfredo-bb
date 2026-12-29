<div align="center">

# Hi, I'm Alfredo 👋

### AI Engineer · LLM agents, guardrails and production AI systems

I build AI systems end-to-end, from architecture and LLM integration to deployment, monitoring and iteration, and I like making them safe to put in front of real users.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-alfredobb-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alfredobb/)
[![SubventRadar](https://img.shields.io/badge/SaaS-subventradar.com-1F6FEB)](https://www.subventradar.com)
[![Open to](https://img.shields.io/badge/open%20to-remote%20roles%20%26%20contracts-2EA043)](https://www.linkedin.com/in/alfredobb/)
</div>

## What I work on

- 🏭 **In production at an energy retailer:** LLM assistants on top of internal APIs, voice agents that call customers, and automated quality evaluation of call-center calls.
- 🛡️ **AI security:** deterministic guardrails for LLM apps, and an agent that red-teams them.
- 🚀 **My own product:** [SubventRadar](https://www.subventradar.com), a SaaS that classifies public grants for advisory firms every day with Claude and serves them over MCP.

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| 🛡️ [**llm-firewall**](https://github.com/alfredo-bb/llm-firewall) | Guardrails for LLM apps: prompt-injection detection, PII masking and tool-call authorization behind an OpenAI-compatible proxy, with a benchmark that gates CI. | Python · FastAPI · Langfuse |
| 🎯 [**red-team-agent-for-llm**](https://github.com/alfredo-bb/red-team-agent-for-llm) | Attacks a chat endpoint, mutates failed attacks and verifies each breach objectively. Reports mapped to the OWASP LLM Top 10. | Python · httpx · Typer |
| 📡 [**subventradar**](https://github.com/alfredo-bb/subventradar) | Grant alerts for advisory firms: 19 official sources, LLM classification per client, daily email and an MCP server. | FastAPI · PostgreSQL · Claude · GCP |
| 🗺️ [**project-map-agent**](https://github.com/alfredo-bb/project-map-agent) | Static analysis that explains an unfamiliar AI codebase: agents, tools, prompts and entry points, with file and line for every fact. | Python `ast` · zero dependencies |
| 🤖 [**ai-job-market-intelligence-bot**](https://github.com/alfredo-bb/ai-job-market-intelligence-bot) | Daily job-market pipeline: scraping, LLM extraction, dbt on Postgres and a RAG agent on Telegram. | LangGraph · dbt · Redis · RAG |

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,redis,docker,gcp,githubactions,react,ts" alt="Python, FastAPI, PostgreSQL, Redis, Docker, GCP, GitHub Actions, React, TypeScript" />
</p>

**LLM & agents:** Anthropic Claude · OpenAI · LangGraph · MCP · RAG (ChromaDB, BM25) · Retell AI voice agents<br>
**Quality & ops:** Langfuse · evals and benchmarks · pytest · mypy · CI/CD

## How I work

- **The LLM proposes, code decides.** Anything that must not fail goes through deterministic, testable checks.
- **Measure before claiming.** Every project ships with tests, evals or a benchmark, including where it fails.
- **Ship, then iterate.** Observability from day one, so I can see what users actually hit.

<div align="center">

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/alfredobb/)

</div>
