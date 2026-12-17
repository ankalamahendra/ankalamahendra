# Mahendra Ankala

**Data Analyst & AI/Data Science Graduate · Python, SQL, Power BI, Backend & LLM Applications**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mahendra2004-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mahendra2004/)
[![GitHub](https://img.shields.io/badge/GitHub-ankalamahendra-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ankalamahendra)
[![Email](https://img.shields.io/badge/Email-ankalamahendra4278%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ankalamahendra4278@gmail.com)
![Location](https://img.shields.io/badge/Location-Bangalore%2C%20India-2EA44F?style=flat-square)

I am a **B.Tech graduate in Artificial Intelligence and Data Science** from **SIMATS Engineering College** (**CGPA: 8.49**), selected for **TCS Ninja** and awaiting joining. I build end-to-end **data analytics pipelines, interactive Power BI Star Schema dashboards, modular Python/FastAPI backends, and RAG/LLM applications**—with a strong focus on clean data modeling, automated testing, and business-ready storytelling.

- **Target Roles:** Data Analyst · Business Intelligence (BI) Analyst · Junior Data / Analytics Engineer · Python & AI Application Developer
- **Core Strengths:** End-to-End ETL (`Python`, `Pandas`, `SQL`) · BI Modeling (`Power BI`, `Power Query M`, `DAX`, `Star Schema`) · Testing (`Pytest`) · Applied AI (`FastAPI`, `RAG`, `FAISS`)

---

## Technical Skills

| Domain | Technologies & Tools |
|---|---|
| **Data & BI Analytics** | Power BI, DAX, Power Query (M), Star Schema Modeling, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, Excel |
| **Databases & Querying** | MySQL, SQLite, PostgreSQL (SQLAlchemy), SQL (CTEs, Window Functions, Joins, Aggregations) |
| **Programming Languages** | Python, SQL, Java |
| **Backend & App Frameworks** | FastAPI, Pydantic, SQLAlchemy, Streamlit, REST APIs, Server-Sent Events (SSE) |
| **LLM & Retrieval Systems** | OpenAI-compatible APIs, Retrieval-Augmented Generation (RAG), FAISS, OpenAI Embeddings, Hugging Face Sentence Transformers |
| **AI & Machine Learning** | Scikit-learn, Machine Learning, Deep Learning, Statistical Validation (SPSS) |
| **DevOps, Testing & Tooling** | Git, GitHub, Pytest, Docker, Docker Compose, VS Code |

---

## Featured Projects

### 1. [IPL 2026 Data Analytics – End-to-End Performance Analysis & Best Playing XI Selection](https://github.com/ankalamahendra/IPL-2026-Data-Analytics-Project)

An end-to-end cricket analytics pipeline and **5-page Power BI Star Schema dashboard** processing official Cricsheet ball-by-ball JSON data across the **IPL 2026 season (`74` matches, `17,527` deliveries, `202` players, `10` franchises)**.

- **Problem Solved:** Replaces intuition-based player evaluation with an auditable statistical pipeline and interactive BI dashboard to select a balanced **Best IPL 2026 Playing XI** across batting, wicketkeeping, all-rounder, and bowling roles.
- **Key Implementation & Results:**
  - **Automated ETL & Data Quality:** Flattened `74` nested Cricsheet JSON files in Python/Pandas, standardized `13` venues and player-ID collisions (`155` cells resolved), and verified **11/11 data-quality checks** plus **7/7 automated `pytest` tests** (including Super Over isolation and innings score reconciliation).
  - **Cricket-Accurate Feature Engineering:** Engineered **61 player-level and 26 team-level KPIs** across Powerplay (1–6), Middle (7–15), and Death (16–20) phases following official scoring rules (wides vs. no-balls, bowler-credited wickets, `O.B` overs vs. decimal math).
  - **Power BI Star Schema & DAX:** Built a **15-relationship Star Schema** (`FactMatches`, `FactDeliveries`, 5 Dimensions, disconnected `DimOpponent`) using **Power Query (M)** and **50+ DAX measures** (`USERELATIONSHIP`, `SUMMARIZE`, `RANKX`, dynamic What-If sliders) powering a **5-page interactive report**.
  - **Best Playing XI & SQL Layer:** Built a configurable multi-metric composite scoring model (`player_roles.csv` + `select_best_xi.py`) and a **10-query MySQL analytical suite** (`CTEs`, `JOINs`, subqueries, `RANK`/`DENSE_RANK`/`ROW_NUMBER` window functions).
- **Tech Stack:** `Python` · `Pandas` · `NumPy` · `Pytest` · `Power Query (M)` · `Power BI` · `DAX` · `Star Schema` · `MySQL` · `Matplotlib` · `Seaborn`

---

### 2. [End-to-End LLM-Based Conversational AI Application](https://github.com/ankalamahendra/llm-chatbot) · [Live Demo](https://llm-chatbo-84zq5yv4sw783rcnkrvrld.streamlit.app/)

A modular, full-stack conversational AI web application delivering a ChatGPT-style experience with persistent multi-session memory, token streaming, and document-grounded Question Answering.

- **Problem Solved:** Provides a unified, extensible interface for multi-turn LLM conversations and private document Q&A without coupling the application to a single LLM or embedding vendor.
- **Key Engineering & Implementation Details:**
  - **Backend API:** Built with FastAPI and Pydantic v2 validation, exposing REST endpoints and SSE streaming (`/chat/stream`) with automatic retry handling for transient API failures.
  - **Persistence & Memory:** SQLAlchemy ORM supporting SQLite and PostgreSQL, paired with a sliding context window and LLM-driven running conversation summarization across independent chat sessions.
  - **RAG Pipeline:** Supports `.pdf` and `.txt` uploads, recursive text chunking, OpenAI or Hugging Face Sentence Transformer embeddings, and `FAISS` (`IndexFlatIP`) similarity retrieval with source and page citations.
  - **Quality & Deployment:** Configurable AI personalities, token usage tracking, Markdown/JSON export, Docker & Docker Compose support, and an offline `pytest` suite (`test_api.py`, `test_memory.py`, `test_rag.py`, `test_frontend_safeguards.py`).
- **Tech Stack:** `Python` · `FastAPI` · `Streamlit` · `SQLAlchemy` · `SQLite` / `PostgreSQL` · `FAISS` · `OpenAI-compatible APIs` · `Sentence Transformers` · `Docker` · `Pytest`

---

### 3. [Retail Sales and Customer Segmentation](https://github.com/ankalamahendra/retail-sales-customer-segmentation)

End-to-end retail analytics workflow transforming transaction records into customer segments and interactive business reporting.

- **Problem Solved:** Converts raw multi-country e-commerce transactions (UCI Online Retail II dataset) into actionable customer retention segments and revenue trend visibility.
- **Key Implementation Details:**
  - Performed data cleaning, exploratory data analysis (EDA), and **RFM (Recency, Frequency, Monetary)** customer segmentation in Python.
  - Built a 2-page interactive Power BI dashboard covering sales overview and customer segment distribution.
- **Tech Stack:** `Python` · `Pandas` · `Matplotlib` · `Jupyter Notebook` · `Power BI` · `Excel`

---

### 4. [Photocatalytic Dye Removal Optimization using Machine Learning](https://github.com/ankalamahendra/photocatalytic-dye-removal-optimization)

Comparative machine learning and deep learning research study predicting photocatalytic dye removal efficiency using Cu-Ce/SnO2 nanoparticles.

- **Problem Solved:** Models complex nonlinear relationships in photocatalytic degradation experiments to identify high-accuracy predictive models and validate performance improvements statistically.
- **Key Implementation & Results:**
  - Evaluated Deep Neural Network (DNN) and Random Forest models on experimental data.
  - Achieved **91.10% accuracy** with the Deep Neural Network compared to **81.00%** with Random Forest, statistically validated via SPSS paired t-test (`p = 0.002 < 0.05`).
  - Awarded **Best Poster Award** at the Global Tech Star Summit.
- **Tech Stack:** `Python` · `Pandas` · `NumPy` · `Scikit-learn` · `Deep Neural Networks` · `SPSS`

---

## Highlights & Current Focus

- **TCS Ninja Select** · **B.Tech AI & Data Science (CGPA: 8.49)** · **Best Poster Award** (Global Tech Star Summit)
- Building reproducible **Data Analytics & BI pipelines** (`Python`, `SQL`, `Power BI`, `Pytest`)
- Strengthening **Data Structures & Algorithms**, SQL query optimization, and **Generative AI / RAG** engineering

---

## Connect With Me

- **LinkedIn:** [linkedin.com/in/mahendra2004](https://www.linkedin.com/in/mahendra2004/)
- **GitHub:** [github.com/ankalamahendra](https://github.com/ankalamahendra)
- **Email:** [ankalamahendra4278@gmail.com](mailto:ankalamahendra4278@gmail.com)
