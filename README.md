<h1 align="center">Hi, I'm Vibhanshu 👋</h1>

<p align="center">
  <b>ML · LLMs · Agentic systems</b><br/>
  I build and evaluate models in Python and PyTorch, and I report the numbers, including the ones where an idea didn't hold up.
</p>

<p align="center">
  <a href="https://linkedin.com/in/singh-vibhanshu"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://kaggle.com/vibhanshus"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle"/></a>
  <a href="mailto:singh.vibhxnshu@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Codeforces-Specialist%20(1403)-1F8ACB?style=flat-square&logo=codeforces&logoColor=white" alt="Codeforces Specialist"/>
</p>

---

### About me

- 🎓 B.Tech CSE (2024–2028) at **PSIT Kanpur**
- 🧪 **ML Intern @ Flyrank AI** (Jul–Sep 2026): built a leakage-aware search-content review workflow over **57,459 pages from 32 clients**. It reached **57.17% Precision@20** under five-fold client-grouped CV, **+18.91 pp** over the fixed-rule baseline.
- 🤖 Currently working on **coding-agent runtimes, RAG, and LLM evaluation**
- 🔧 Contributing fixes to open-source AI infrastructure (vector DBs, RAG frameworks, LLM serving)
- 🔭 Astrophile and computer freak

---

### 🚀 Featured projects

<table>
<tr>
<td width="33%" valign="top">

#### 🧠 [NAAW](https://github.com/vibhanshu-s/naaw_v0)
**Agentic coding runtime**

A layer above coding agents (Claude Code, Codex, Gemini CLI, Cursor). It provides a bounded MCP Context Server, SQLite engineering memory, and planned changes that run in Git worktrees and are verified before merge.

- **−79.8% tokens** for context acquisition (4,279 → 864)
- Correctness **27/28 → 28/28** across 5 fixture repos
- On an 8-task end-to-end A/B, NAAW scored 6/8 and the baseline 7/8, so the task-level benefit is **not yet proven**

`TypeScript` `React` `Tauri` `SQLite` `MCP`

</td>
<td width="33%" valign="top">

#### 🕵️ [Authenfy](https://github.com/vibhanshu-s/authenfy)
**Deepfake detection**

Screens images and videos for facial-manipulation signals by fusing EfficientNet-B0 features with DCT and pHash features in an MLP. It ships a versioned evidence bundle with SHA-256 hashes, plus optional on-chain anchoring of results.

- **92.7% accuracy** (+4.0 pp over the 88.7% baseline)
- **0.943 AUROC**, **0.957 F1** on FF++ C23
- pHash frame reuse gave **+11.9% throughput** (92.1 vs 82.3 FPS), but the bootstrap CI for the accuracy gain includes zero

`PyTorch` `ONNX` `OpenCV` `Solidity`

</td>
<td width="33%" valign="top">

#### 📰 Record
**Multilingual news verification** · *private repo*

A Chromium extension and FastAPI service that check news against retrieved evidence. Answers come with exact quoted citations, and each user's check history stays private.

- English, **all 22 scheduled Indian languages**, and Hinglish
- Extractive RAG by default, with optional LLM explanation clearly labelled
- SSRF-protected fetching, Postgres on Heroku
- **346 Python + 4 JS** contract tests pass; verification accuracy **not yet benchmarked**

`Python` `FastAPI` `PostgreSQL` `RAG` `TypeScript`

</td>
</tr>
</table>

<details>
<summary><b>More things I've built</b></summary>
<br/>

| Project | What it is |
| --- | --- |
| [slothsort](https://github.com/vibhanshu-s/slothsort) | Local-first file tidy-up assistant powered by Gemma + Ollama |
| [briefmint](https://github.com/vibhanshu-s/briefmint) | Local-first AI brief-to-scope assistant for freelancers (Gemma + Ollama) |
| [hashgate](https://github.com/vibhanshu-s/hashgate) | Post-quantum session keys for AI payment agents: WOTS signatures verified in Solidity |
| [leash-solana](https://github.com/vibhanshu-s/leash-solana) | Spending limits for AI agents, enforced by a Solana program |
| [FlyrankAI-Internship](https://github.com/vibhanshu-s/FlyrankAI-Internship) | Notebooks from my ML internship |

</details>

---

### 🔀 Recently merged open-source PRs

<!-- MERGED-PRS:START -->
| Repo | PR | Merged |
| --- | --- | --- |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | [fix(python): skip null texts when reranking with watsonx.ai](https://github.com/lancedb/lancedb/pull/5337) | 2026-12-01 |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | [fix(python): skip null texts when reranking with VoyageAI](https://github.com/lancedb/lancedb/pull/5336) | 2026-12-01 |
| [deepset-ai/haystack-core-integrations](https://github.com/deepset-ai/haystack-core-integrations) | [fix(faiss): raise on repeated IDs within a batch under DuplicatePolicy.FAIL](https://github.com/deepset-ai/haystack-core-integrations/pull/4332) | 2026-11-30 |
<!-- MERGED-PRS:END -->

<sub>This list refreshes daily through a GitHub Action. I also have PRs in review at vLLM, Kubeflow, Dagster, LangChain-MongoDB and API Dash.</sub>

---

### 🛠️ Tech stack

**ML / AI**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white"/>
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>

**LLM / GenAI:** RAG · agentic workflows · MCP · context design · LLM evaluation · prompt engineering

**Languages**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/>

**Backend & tools**<br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>

---

### 🏆 Highlights

- **Codeforces** Specialist (1403) · **HackerRank** 5★ Problem Solving · **LeetCode** 250+ solved
- **Kaggle**: feature engineering, CV, and ensembles across scientific ML, medical imaging, and tabular tasks
- Finalist in multiple college hackathons
- Certifications: **Machine Learning Specialization** (Stanford / Andrew Ng) · **PBEL Generative AI** (IBM)

---

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=vibhanshu-s&show_icons=true&hide_border=true&count_private=true&theme=transparent" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vibhanshu-s&layout=compact&hide_border=true&theme=transparent" alt="Top languages"/>
</p>
