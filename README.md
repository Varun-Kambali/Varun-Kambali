<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Varun Kambali, AI Engineer in Bengaluru" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://varun-kambali.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-12291F?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/varunkambali"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-12291F?style=for-the-badge"></a>
  <a href="mailto:kambalivarun@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-12291F?style=for-the-badge"></a>
</p>

## Hi, I’m Varun

I like getting to the root of things. Give me a system that is misbehaving and I’ll go looking for the bottleneck that is actually causing it, and for the pattern that isn’t obvious at first glance but matters to the people who use it.

I’m a Senior AI Engineer at Searce in Bengaluru. For 3+ years I’ve built LLM systems that run in production on Google Cloud (retrieval, agents, search and evaluation) for enterprise clients in SaaS, legal and travel. More about me on my [portfolio](https://varun-kambali.github.io).

## What I’ve shipped at work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://varun-kambali.github.io/?line=E1"><img align="left" src="assets/92.svg" width="132" alt="92, in yellow dots among green ones"></a>

**92% execution accuracy on 500+ evaluation questions.** I built an NL2SQL and vector-search reporting agent for executive leadership in 20 markets. A self-correcting loop validates and repairs the SQL before it runs.

</td>
<td width="50%" valign="top">
<a href="https://varun-kambali.github.io/?line=E5"><img align="left" src="assets/10m.svg" width="132" alt="10M, in yellow dots among green ones"></a>

**Search over 10M+ screenshots, audio, video and files.** I led 3 engineers building search for a screen-capture SaaS and migrated it from Vertex AI Vector Search to PGVector hybrid ranking (HNSW, weighted RRF), making keywords and phrases easier to find.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://varun-kambali.github.io/?line=E3"><img align="left" src="assets/5.svg" width="132" alt="5, in yellow dots among green ones"></a>

**Tenant onboarding cut from 1&#8288;–&#8288;2&nbsp;days to under 5 minutes.** I architected a multi-tenant RAG platform (FastAPI, PostgreSQL, Azure AD SSO) with a 4-stage agent pipeline: routing, datastore selection, grounded synthesis and citation verification.

</td>
<td width="50%" valign="top">
<a href="https://varun-kambali.github.io/?line=E6"><img align="left" src="assets/2m.svg" width="132" alt="2M, in yellow dots among green ones"></a>

**2M+ captures a month made searchable.** I built the event-driven Gemini pipeline behind that search (Pub/Sub, Cloud Functions, BigQuery): OCR, speaker-labelled transcription and metadata extraction.

</td>
</tr>
</table>

- **New-market onboarding from multi-day deployments to under a minute.** I designed a config-driven, partitioned BigQuery ingestion engine for the reporting agent’s 20 markets, so adding one is a config change.
- **The AI team’s standard for choosing models.** My evaluation tool runs 5+ models in parallel on the same prompts, scores them with a Gemini Flash judge on 4 criteria, and adds latency and token cost (async Python, LiteLLM, Streamlit).
- **An MVP that became a production engagement.** I led discovery, design and delivery of a Gemini Enterprise MVP with a custom BigQuery natural-language analytics agent over 10 datasets (100+ tables).

## Open-source projects

I build these in my own time, and each one ships with its own evals.

<!-- sync:projects:start -->
### [Meal-planner multi-agent](https://github.com/Varun-Kambali/meal-planner-agents)

<img alt="Two fields of 553 dots, one dot per recipe. With one model call 46 are lit; with the agents 479 are." src="assets/recipes.svg" width="100%">

**479 of 553 recipes pass every check, against 46 of 553 when a single model call writes the whole week.** Evals gate CI, and the Langfuse traces mask every string except ids.

I follow a meal plan I wrote myself. Writing the rules was quick; finding recipes that hit each meal’s numbers, fit my kitchen and don’t repeat was the slow part. Here you enter your plan’s rules once, LangGraph agents write a week of recipes, my nutrition MCP server supplies every number, and plain Python checks each recipe and day, sending failures back for repair. Then it tracks what you actually eat against the plan.

[Live demo](https://varun-kambali.github.io/meal-planner-agents/) · [Why I built it](https://github.com/Varun-Kambali/meal-planner-agents/blob/main/docs/case-study.md) · [Eval results](https://github.com/Varun-Kambali/meal-planner-agents/blob/main/evals/results/summary.md)

### [Household docs vault](https://github.com/Varun-Kambali/household-docs-vault) · in progress

<img alt="Arca on a phone, on a made-up household: Home, a question answered with the date boxed on the policy page, Add, and Coming up." src="https://raw.githubusercontent.com/Varun-Kambali/household-docs-vault/main/docs/images/arca-phone.png" width="100%">

**On 187 synthetic test papers, 99.4% of the fields came out exactly right and none was filed wrong without a flag.**

Bills, warranties and insurance policies end up scattered, renewals get missed, and people won’t upload these papers to a cloud LLM. So I’m building Arca, which runs on my Mac. Local open-weight models read each paper from one inbox and file it under the right person, it reminds me before a renewal, and a question like “when does the vehicle policy expire?” gets the date, with the page and line it came from. It works from my phone too.

[Why I built it](https://github.com/Varun-Kambali/household-docs-vault/blob/main/docs/case-study.md) · [Eval results](https://github.com/Varun-Kambali/household-docs-vault/blob/main/evals/results/summary.md)

### [Nutrition MCP server](https://github.com/Varun-Kambali/nutrition-mcp)

<img alt="A thali drawn in 107 dots, 41 dishes and 66 ingredients, beside the answer to one question: 2 rotis and a katori of rajma hold 14.3 g of protein." src="assets/thali.svg" width="100%">

**From memory, Gemini was off by 16.0% on calories.** With the server’s tools it used the computed totals on 26 of 26 questions. A CI gate checks 18 dishes against independent CoFID and USDA records, at 18.7% average calorie error.

When I asked AI assistants how much protein is in 2 rotis and a katori of rajma, I got a confident number with no source and no portion. So I built an open-source MCP server that any agent can call for sourced nutrition on 41 Indian dishes and 66 ingredients, in grams or household measures. Dish values are computed in code from USDA and CoFID ingredient data and recipes I wrote, so the model never does the arithmetic.

[Why I built it](https://github.com/Varun-Kambali/nutrition-mcp/blob/main/docs/case-study.md) · [Eval results](https://github.com/Varun-Kambali/nutrition-mcp/blob/main/evals/results/summary.md)
<!-- sync:projects:end -->

<sub>Updated <!-- sync:stamp:start -->22 Dec 2026<!-- sync:stamp:end --></sub>

## Arsenal

| Area | Tools and patterns |
|---|---|
| **LLMs & agents** | ![Gemini](https://img.shields.io/badge/Gemini-12291F?style=flat-square&logo=googlegemini&logoColor=FBD24E) ![Claude](https://img.shields.io/badge/Claude-12291F?style=flat-square&logo=claude&logoColor=FBD24E) ![LangGraph](https://img.shields.io/badge/LangGraph-12291F?style=flat-square&logo=langgraph&logoColor=FBD24E) ![Google ADK](https://img.shields.io/badge/Google_ADK-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E) ![LlamaIndex](https://img.shields.io/badge/LlamaIndex-12291F?style=flat-square) ![LiteLLM](https://img.shields.io/badge/LiteLLM-12291F?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-12291F?style=flat-square&logo=ollama&logoColor=FBD24E) |
| **Patterns** | ![RAG](https://img.shields.io/badge/RAG-2C6350?style=flat-square) ![Agent pipelines](https://img.shields.io/badge/Agent_pipelines-2C6350?style=flat-square) ![NL2SQL](https://img.shields.io/badge/NL2SQL-2C6350?style=flat-square) ![MCP servers](https://img.shields.io/badge/MCP_servers-2C6350?style=flat-square) ![Structured outputs](https://img.shields.io/badge/Structured_outputs-2C6350?style=flat-square) ![Citation verification](https://img.shields.io/badge/Citation_verification-2C6350?style=flat-square) |
| **Retrieval & data** | ![PostgreSQL / PGVector](https://img.shields.io/badge/PostgreSQL_%2F_PGVector-12291F?style=flat-square&logo=postgresql&logoColor=FBD24E) ![BigQuery](https://img.shields.io/badge/BigQuery-12291F?style=flat-square&logo=googlebigquery&logoColor=FBD24E) ![Vertex AI Vector Search](https://img.shields.io/badge/Vertex_AI_Vector_Search-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E) ![FAISS](https://img.shields.io/badge/FAISS-12291F?style=flat-square) ![Neo4j](https://img.shields.io/badge/Neo4j-12291F?style=flat-square&logo=neo4j&logoColor=FBD24E) ![Hybrid search (HNSW + RRF)](https://img.shields.io/badge/Hybrid_search_(HNSW_%2B_RRF)-2C6350?style=flat-square) |
| **Evaluation** | ![LLM-as-judge](https://img.shields.io/badge/LLM--as--judge-2C6350?style=flat-square) ![Model benchmarking](https://img.shields.io/badge/Model_benchmarking-2C6350?style=flat-square) ![Evals in CI](https://img.shields.io/badge/Evals_in_CI-2C6350?style=flat-square) ![LangSmith](https://img.shields.io/badge/LangSmith-12291F?style=flat-square&logo=langchain&logoColor=FBD24E) ![Langfuse](https://img.shields.io/badge/Langfuse-12291F?style=flat-square) |
| **Google Cloud** | ![Vertex AI](https://img.shields.io/badge/Vertex_AI-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E) ![Gemini Enterprise](https://img.shields.io/badge/Gemini_Enterprise-12291F?style=flat-square&logo=googlegemini&logoColor=FBD24E) ![Cloud Run](https://img.shields.io/badge/Cloud_Run-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E) ![Cloud Functions](https://img.shields.io/badge/Cloud_Functions-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E) ![Pub/Sub](https://img.shields.io/badge/Pub%2FSub-12291F?style=flat-square&logo=googlepubsub&logoColor=FBD24E) |
| **Backend** | ![Python](https://img.shields.io/badge/Python-12291F?style=flat-square&logo=python&logoColor=FBD24E) ![FastAPI](https://img.shields.io/badge/FastAPI-12291F?style=flat-square&logo=fastapi&logoColor=FBD24E) ![SQL](https://img.shields.io/badge/SQL-12291F?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-12291F?style=flat-square&logo=typescript&logoColor=FBD24E) ![React](https://img.shields.io/badge/React-12291F?style=flat-square&logo=react&logoColor=FBD24E) ![Docker](https://img.shields.io/badge/Docker-12291F?style=flat-square&logo=docker&logoColor=FBD24E) ![Streamlit](https://img.shields.io/badge/Streamlit-12291F?style=flat-square&logo=streamlit&logoColor=FBD24E) ![CI/CD](https://img.shields.io/badge/CI%2FCD-12291F?style=flat-square&logo=githubactions&logoColor=FBD24E) |

## Certified

[![Google Cloud Professional ML Engineer](https://img.shields.io/badge/Google_Cloud-Professional_ML_Engineer-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E&labelColor=2C6350)](https://www.credly.com/badges/fc7321c1-5f35-4efa-bbdc-9a7fc50a396c/public_url)
[![Google Cloud Professional Data Engineer](https://img.shields.io/badge/Google_Cloud-Professional_Data_Engineer-12291F?style=flat-square&logo=googlecloud&logoColor=FBD24E&labelColor=2C6350)](https://www.credly.com/badges/f01c5619-78fe-4579-b777-d2562682709d/public_url)
[![Gemini Enterprise Deployment](https://img.shields.io/badge/Partner_Specialist-Gemini_Enterprise_Deployment-12291F?style=flat-square&logo=googlegemini&logoColor=FBD24E&labelColor=2C6350)](https://www.credly.com/badges/f5f99e6d-0f08-45de-b012-68b6bdfeef9e/public_url)
[![Gemini Enterprise Agent Development](https://img.shields.io/badge/Partner_Specialist-Gemini_Enterprise_Agent_Development-12291F?style=flat-square&logo=googlegemini&logoColor=FBD24E&labelColor=2C6350)](https://www.credly.com/badges/9c00a470-a883-4dbb-b8cf-a7c9ab90938d/public_url)
[![Claude Certified Architect, Foundations](https://img.shields.io/badge/Anthropic-Claude_Certified_Architect_Foundations-12291F?style=flat-square&logo=anthropic&logoColor=FBD24E&labelColor=2C6350)](https://www.credly.com/badges/3fbe6b0c-df1b-4581-9262-d668d5edcb5f/public_url)

**Awards:** Core Contributor Award 2025 and Performer of the Month, March 2024, both at Cloudside · 1st place, National Conference Project Exhibition (100+ teams)
