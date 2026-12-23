# Hi, I'm Muhammad Akhtar Quddus 👋

**Utility CIS, AMI & Smart Metering Consultant · Builder of AI tools for utility data**

📍 Islamabad, Pakistan  ·  🌐 [Portfolio](https://akhterquddus-ops.github.io)  ·  🔗 [LinkedIn](https://linkedin.com/in/akhterquddus)  ·  📊 [Kaggle](https://www.kaggle.com/muhammadakhtarquddus)  ·  📄 [Download my CV](./Muhammad_Akhtar_Quddus_CV.pdf)  ·  💼 [Upwork](https://www.upwork.com/freelancers/~0181df082417b33563)  ·  🟢 [Fiverr](https://www.fiverr.com/akhterquddusit)

I bring 22 years in IT, including 17+ years in power utilities, with hands-on leadership across CIS, AMI, billing, and large-scale digital transformation programs—from business requirements to implementation and go-live.

Now I'm turning that domain experience into practical **Generative AI solutions for utilities**.

Through **AsaanDigital Applications**, I build secure, on-premise AI products that allow utility managers to **ask questions, explore insights, and make decisions using their own enterprise data—without sending sensitive data outside their organization.**

---

### 🚀 Featured products

#### ⚡ [Utility Data Copilot](https://github.com/akhterquddus-ops/utility-data-copilot)
Utility Data Copilot is an on-premise Generative AI assistant for electricity utilities. You ask a question in plain English about customers, billing, collection, energy loss or AMI meter data. On one screen you get the **answer, the SQL behind it and a chart**.

- **Fully on-premise.** It runs on a local open-source LLM through Ollama, so no customer data leaves the utility's network. It connects to SQL Server and Oracle through read-only accounts.
- **Semantic layer.** Business views, utility rules and worked examples let it answer **27 of 27** questions on a synthetic utility evaluation set (23 data questions + 4 that must be refused), with 1 fixed by automatic self-correction. The set covers consumers, meters, billing, collection, losses, smart meters and complaints.
- **Safety guardrails.** A SQL validator **blocked 20/20 attack attempts** in testing. Failed queries correct themselves, and there is role-based sign-in, session timeout and a full audit log.
- **Ready for deployment.** It has an Admin console for non-developers, an Implementation Guide, a User Manual and a test-case pack.

`Python` `Streamlit` `Ollama` `SQL Server` `Oracle` `NL-to-SQL` `RAG` `Prompt engineering`

#### 📘 [Utility Rules Copilot · CSM Help Desk](https://github.com/akhterquddus-ops/utility-rules-copilot)

A help desk for DISCO staff and consumers that answers questions from the NEPRA Consumer Service Manual in English or Roman Urdu. Every answer shows the exact clause, the deciding sentence highlighted, and a copy-ready reply for WhatsApp or a complaint ticket.

- **Cited answers:** the right clause is found for 33 of 36 test questions (Roman Urdu 16/17), with 0 invented clause references.
- **Exact calculators:** sanctioning officer and connection time frame, transformer rules, security deposit, house load, straight from the CSM tables with no AI.
- **Browse and search** all 304 clauses, with a link to the official NEPRA PDF.
- Runs locally on open-source models (Ollama); companion to Utility Data Copilot.

`Python` `Streamlit` `Ollama` `ChromaDB` `RAG` `Roman Urdu`

#### 🧪 [text-to-sql-starter](https://github.com/akhterquddus-ops/text-to-sql-starter)
An open-source, tested reference implementation of the same approach on a demo retail database: semantic layer, SQL safety validator, read-only execution and an evaluation harness. With a small local model (qwen2.5-coder:7b), the semantic layer took accuracy from **4/20 to 16/20**, and the validator blocked all **21/21** SQL attacks. Code, tests and results are public.

`Python` `sqlglot` `Ollama` `Streamlit` `pytest` `GitHub Actions`
#### 🔍 [Loss Lens](https://github.com/akhterquddus-ops/loss-lens) · Global Energy Hackathon 2026
An AI copilot that shows distribution companies where electricity is being lost or stolen, and which customers are being overbilled. Managers get feeders ranked by loss, a risk-ranked inspection list with plain-English reasons and a field work order (English + Urdu), a fair-billing screen with the refund due, and plain-English questions answered with the SQL behind them.

- **Results on a synthetic utility** (30 feeders, 6,000 smart meters, 92 days): 284 meters flagged for inspection with **100% precision and 99% recall**, all 5 hook-theft feeders ranked in the top 5, and **72/72** overbilled customers found.
- **Guardrails:** one read-only SELECT on allow-listed tables, **8/8** attack attempts blocked, and a full audit log. A human approves every inspection.
- **Model-agnostic:** Claude, OpenAI, Gemini or a fully on-premise model via Ollama, and every screen still works offline with no AI key.

`Python` `Streamlit` `DuckDB` `NL-to-SQL` `Ollama` `AMI analytics`

#### 🪦 [Grave Digger](https://github.com/akhterquddus-ops/grave-digger) · Kiroween 2026 · [Live demo](https://grave-digger.streamlit.app)
Raises legacy utility-billing code from the dead. It reads an old Oracle PL/SQL billing package, explains in plain English what it really does, maps what depends on what, ports it to modern Python, and **proves the port is correct**: property-based tests bill thousands of random customers in Oracle and in Python, and the bills must match to the paisa. The live demo replays 2,006 bills billed by real Oracle. Open source (MIT) · [Demo video](https://youtu.be/KYHCp-cCY8E)

`Python` `Oracle PL/SQL` `Kiro` `MCP` `Property-based testing` `Streamlit`

#### 📱 Karobar360 · [Google Play](https://play.google.com/store/apps/details?id=com.asaandigital.karobar360)
A free Android app for shopkeepers and households to keep their khata, installments, committees and daily expenses, with voice entry in Urdu or English. Data stays on the phone. I built it end to end, from concept and design to Play Store release.

#### 🧠 [genai_sql_assistant](https://github.com/akhterquddus-ops/genai_sql_assistant)
My earlier, simpler text-to-SQL demo on a SQL Server sales database.

#### 📓 [genai-course](https://github.com/akhterquddus-ops/genai-course)
My Generative AI course notebooks and exercises.

---

### 🔬 Research & ML practice

#### 🧩 [PLSQL-Fix](https://github.com/akhterquddus-ops/plsql-fix) · Kaggle Gemma 4 Paper Track
A benchmark of 30 self-written Oracle PL/SQL bug-fix tasks with utPLSQL tests, where the bug often hides in a trigger, view, synonym or object type away from the code the test calls. Across 708 runs with local Gemma 4 agents, Oracle's own dependency graph was the best single way to find context: a 4B model fixed **73%** of cross-object bugs in the right place (61% with embedding search, 0% without context) using 28% less context. Graph plus search reached **80%**, and **100%** with Gemma 4 26B on the hidden-dependency tasks.   [Paper](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/plsql-fix-does-oracles-dependency-graph-help-a-l) · [Dataset](https://www.kaggle.com/datasets/muhammadakhtarquddus/plsql-fix-bug-fix-benchmark-for-local-agents) · [Notebook](https://www.kaggle.com/code/muhammadakhtarquddus/plsql-fix-reproduce-the-paper-s-tables)

`Oracle PL/SQL` `utPLSQL` `Python` `Ollama` `Gemma 4` `bge-m3`

#### 🚢 [Titanic ML](https://github.com/akhterquddus-ops/titanic-ml) · Kaggle score 0.80143
An end-to-end machine-learning workflow: baseline, exploration, feature engineering, cross-validation, overfitting diagnosis and error analysis. A family/ticket **group-survival** feature lifted the score past 0.80. The README keeps a full experiment log, including the experiments that did not work.

`Python` `pandas` `scikit-learn` `Jupyter`

---

### 🏭 Utility industry experience

- **IESCO, Pakistan** (with InfoTech Group, a Minsait–Indra partner). I led the smart meter Mass Deployment System (campaign and workforce management). The rollout has passed **1.2 million meters**, about 7x the original scope, and I trained 300+ IESCO staff on the new billing system.
- **EWA, Bahrain.** I delivered CIS, AMI and billing work at the same time as the IESCO program.
- **K-Electric.** I delivered 20+ full-lifecycle SAP IS-U projects over 13 years, then worked as Analytics Manager building KPI dashboards for senior leadership.

### 🛠️ Tools & skills

**Generative AI:** Local LLMs (Ollama) · Natural-language-to-SQL · Semantic layer design · RAG · AI evaluation · AI safety guardrails
**Utility platforms:** SAP IS-U · Onesait Utilities (CIS / Workforce / Portal / Mobile) · SAP Fiori
**Machine learning:** scikit-learn · Feature engineering · Cross-validation · Error analysis · Kaggle
**Data:** Microsoft SQL Server (T-SQL) · Oracle PL/SQL · ABAP · Data modeling · Data migration · BI / KPI dashboards
**Engineering:** Python · Streamlit · REST / OData APIs · GitHub · VS Code · GitHub Copilot · Claude · ChatGPT
**Governance:** Read-only access · Role-based access control · Audit logging · On-premise data privacy

### 🎓 Certifications

- SAP Certified Development Associate – SAP Fiori Application Developer (2021)
- Oracle 9i PL/SQL Developer Certified Associate (OCA)

---

💬 **Open to** Utility Technology / GenAI / Forward-Deployed / Technical Program Leadership roles. I'm also happy to talk with utilities interested in piloting Utility Data Copilot.
📫 **Reach me** at akhter.quddus@gmail.com or on [LinkedIn](https://linkedin.com/in/akhterquddus) · [Kaggle](https://www.kaggle.com/muhammadakhtarquddus). For freelance work: [Upwork](https://www.upwork.com/freelancers/~0181df082417b33563) · [Fiverr](https://www.fiverr.com/akhterquddusit).
