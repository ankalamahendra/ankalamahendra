# Mahendra Ankala

**Entry-Level Software Developer · AI & Data Science Graduate · Python, Backend & LLM Applications**

I am a B.Tech graduate in Artificial Intelligence and Data Science from SIMATS Engineering College (CGPA: 8.49), selected for **TCS Ninja** and awaiting joining. I build modular Python applications, REST APIs, data analytics workflows, and end-to-end Large Language Model (LLM) systems—with a focus on clean architecture, maintainable code, and practical problem solving.

- **Primary Interests:** Software Development, Backend Engineering (FastAPI / REST APIs), LLM & RAG Applications, Machine Learning, Data Analytics, Data Engineering
- **Location:** Bangalore, Karnataka, India

---

## Technical Skills

### Applied Skills (Used in Completed Projects)

| Domain | Technologies & Tools |
|---|---|
| **Programming Languages** | Python, Java, SQL |
| **Backend & App Frameworks** | FastAPI, Pydantic, SQLAlchemy, Streamlit, REST APIs, Server-Sent Events (SSE) |
| **LLM & Retrieval Systems** | OpenAI-compatible APIs, Retrieval-Augmented Generation (RAG), FAISS, OpenAI Embeddings, Hugging Face Sentence Transformers, Prompt Engineering |
| **AI & Machine Learning** | Scikit-learn, Machine Learning, Deep Learning, Statistical Validation (SPSS) |
| **Data & Analytics** | Pandas, NumPy, SQLite, MySQL, PostgreSQL (SQLAlchemy support), Power BI, Excel |
| **DevOps & Tooling** | Git, GitHub, Docker, Docker Compose, Pytest, VS Code |

### Currently Learning & Deepening

- **Software Engineering & DSA:** Python application architecture, Data Structures and Algorithms
- **Backend & Data Systems:** Scalable backend design, Data Engineering pipelines and SQL optimization
- **Applied AI:** Production-ready LLM application patterns, Generative AI, and RAG systems

---

## Featured Projects

### 1. [End-to-End LLM-Based Conversational AI Application](https://github.com/ankalamahendra/llm-chatbot) · [Live Demo](https://llm-chatbo-84zq5yv4sw783rcnkrvrld.streamlit.app/)

A modular, full-stack conversational AI web application delivering a ChatGPT-style experience with persistent multi-session memory, token streaming, and document-grounded Question Answering.

- **Problem Solved:** Provides a unified, extensible interface for multi-turn LLM conversations and private document Q&A without coupling the application to a single LLM or embedding vendor.
- **Key Engineering & Implementation Details:**
  - **Backend API:** Built with FastAPI and Pydantic v2 validation, exposing REST endpoints and SSE streaming (`/chat/stream`) with automatic retry handling for transient API failures.
  - **Persistence & Memory:** SQLAlchemy ORM supporting SQLite and PostgreSQL, paired with a sliding context window and LLM-driven running conversation summarization across independent chat sessions.
  - **RAG Pipeline:** Supports `.pdf` and `.txt` uploads, recursive text chunking, OpenAI or Hugging Face Sentence Transformer embeddings, and `FAISS` (`IndexFlatIP`) similarity retrieval with source and page citations.
  - **Quality & Deployment:** Configurable AI personalities, token usage tracking, Markdown/JSON export, Docker & Docker Compose support, and an offline `pytest` suite (`test_api.py`, `test_memory.py`, `test_rag.py`, `test_frontend_safeguards.py`).
- **Tech Stack:** `Python` · `FastAPI` · `Streamlit` · `SQLAlchemy` · `SQLite` / `PostgreSQL` · `FAISS` · `OpenAI-compatible APIs` · `Sentence Transformers` · `Docker` · `Pytest`

---

### 2. [Photocatalytic Dye Removal Optimization using Machine Learning](https://github.com/ankalamahendra/photocatalytic-dye-removal-optimization)

Comparative machine learning and deep learning research study predicting photocatalytic dye removal efficiency using Cu-Ce/SnO2 nanoparticles.

- **Problem Solved:** Models complex nonlinear relationships in photocatalytic degradation experiments to identify high-accuracy predictive models and validate performance improvements statistically.
- **Key Implementation & Results:**
  - Evaluated Deep Neural Network (DNN) and Random Forest models on experimental data.
  - Achieved **91.10% accuracy** with the Deep Neural Network compared to **81.00%** with Random Forest, statistically validated via SPSS paired t-test (`p = 0.002 < 0.05`).
  - Awarded **Best Poster Award** at the Global Tech Star Summit.
- **Tech Stack:** `Python` · `Pandas` · `NumPy` · `Scikit-learn` · `Deep Neural Networks` · `SPSS`

---

### 3. [Retail Sales and Customer Segmentation](https://github.com/ankalamahendra/retail-sales-customer-segmentation)

End-to-end retail analytics workflow transforming transaction records into customer segments and interactive business reporting.

- **Problem Solved:** Converts raw multi-country e-commerce transactions (UCI Online Retail II dataset) into actionable customer retention segments and revenue trend visibility.
- **Key Implementation Details:**
  - Performed data cleaning, exploratory data analysis (EDA), and **RFM (Recency, Frequency, Monetary)** customer segmentation in Python.
  - Built a 2-page interactive Power BI dashboard covering sales overview and customer segment distribution.
- **Tech Stack:** `Python` · `Pandas` · `Matplotlib` · `Jupyter Notebook` · `Power BI` · `Excel`

---

## Current Focus

- Building reliable backend services and clean Python applications
- Strengthening Data Structures & Algorithms problem solving
- Advancing practical Generative AI, RAG, and Data Engineering skills

---

## GitHub Activity

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=ankalamahendra&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9" alt="Mahendra Ankala GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ankalamahendra&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" height="165" />
</p>

---

## Connect With Me

- **LinkedIn:** [linkedin.com/in/mahendra2004](https://www.linkedin.com/in/mahendra2004/)
- **GitHub:** [github.com/ankalamahendra](https://github.com/ankalamahendra)
- **Email:** [ankalamahendra4278@gmail.com](mailto:ankalamahendra4278@gmail.com)
