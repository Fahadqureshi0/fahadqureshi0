<div align="center">

# Fahad Qureshi

[![Typing SVG](https://readme-typing-svg.demolab.com?font=IBM+Plex+Sans&weight=600&size=22&pause=1200&color=0F7A4A&center=true&vCenter=true&width=640&lines=AI+%2F+ML+Engineer;I+build+RAG+assistants+and+tool-calling+agents;Final+year+project%3A+TalentLens;Data+%E2%86%92+model+%E2%86%92+API+%E2%86%92+interface+%E2%86%92+deployment)](https://github.com/Fahadqureshi0)

Software Engineering, The Islamia University of Bahawalpur

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fahad%20Qureshi-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fahad-qureshi-b85664444/)
[![Email](https://img.shields.io/badge/Email-fahadqureshi.dev%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:fahadqureshi.dev@gmail.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-fahadqureshi0-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/fahadqureshi0)
[![Resume](https://img.shields.io/badge/Resume-PDF-2ea44f)](https://github.com/Fahadqureshi0/Fahadqureshi0/raw/main/Fahad_Qureshi_Resume.pdf)
![Profile views](https://komarev.com/ghpvc/?username=Fahadqureshi0&label=Profile%20views&color=0f7a4a&style=flat)

**[⭐ Featured](#featured-projects) · [🧪 Try a demo](#try-a-live-demo) · [📂 More projects](#more-projects) · [🛠 Skills](#technical-skills) · [📈 GitHub stats](#github-stats) · [🎓 Learning](#education-and-learning)**

</div>

I build applied machine learning and LLM systems end to end: data, model, API, interface and deployment. My current focus is RAG assistants and tool-calling agents that answer from real documents and real data.

---

## Try a live demo

Every card below opens a running app in a new tab.

<table>
<tr>
<td width="33%" valign="top">

**🔎 TalentLens**
AI candidate screening with verified quotes

[**Open the app**](https://talentlens-pied.vercel.app) · [Code](https://github.com/Fahadqureshi0/talentlens)

</td>
<td width="33%" valign="top">

**🏢 Company Research Agent**
Researches a company and builds a PDF report

[**Open the app**](https://company-research-agent-sand.vercel.app/) · [Code](https://github.com/Fahadqureshi0/Company-Research-Agent)

</td>
<td width="33%" valign="top">

**🎧 Support Intent Classifier**
Routes support queries by intent

[**Open the app**](https://ai-customer-support-intent-classifier-etcm8es7qjalwytm7yx494.streamlit.app/) · [Code](https://github.com/Fahadqureshi0/AI-Customer-Support-Intent-Classifier)

</td>
</tr>
<tr>
<td valign="top">

**💼 Job Recommendation System**
Matches job listings to skills

[**Open the app**](https://job-recommendation-system-p6arxjfvnvzxuhca2eues7.streamlit.app/) · [Code](https://github.com/Fahadqureshi0/Job-Recommendation-System)

</td>
<td valign="top">

**🤖 HR Assistant RAG Chatbot**
Answers HR questions from documents only

[Code](https://github.com/Fahadqureshi0/HR-Assistant-RAG-Chatbot)

</td>
<td valign="top">

**💬 Reviews Sentiment Analysis**
LSTM classifier with API and web UI

[Code](https://github.com/Fahadqureshi0/Customer-Reviews-Sentiment-Analysis)

</td>
</tr>
</table>

---

## Featured Projects

Click a project to expand it. Inside each one, open **Architecture** to see how it works.

<details open>
<summary><h3>🔎 TalentLens: AI candidate screening where every score comes with a verified quote</h3></summary>

My final year project. The LLM reads, the code verifies and scores, and the recruiter decides.

[![Live demo](https://img.shields.io/badge/Live%20demo-talentlens--pied.vercel.app-2ea44f?logo=vercel&logoColor=white)](https://talentlens-pied.vercel.app)
[![Repository](https://img.shields.io/badge/Repository-talentlens-181717?logo=github&logoColor=white)](https://github.com/Fahadqureshi0/talentlens)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ecf8e?logo=supabase&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-f55036)
![Docker](https://img.shields.io/badge/Docker-2496ed?logo=docker&logoColor=white)

**Why it is different**

- For each job requirement, the model must quote the resume. Code checks that the quote really appears in the text, and a made-up quote is downgraded to `not_shown`
- Scores are computed by code, not by the model, so the same inputs always give the same score
- Recruiters keep control: override any verdict, shortlist, export to CSV. A score never rejects anyone

<details>
<summary><b>Features</b></summary>

| Area | What you get |
|---|---|
| Resume screening | Drag and drop up to 50 PDFs, with scores, verdicts and highlighted quotes |
| Background queue | Postgres-backed queue and worker pool screen candidates in the background |
| GitHub sourcing | Search developers and add them to a job for screening |
| Role suggestions | Upload resumes without a job and get suggested roles |
| Fairness check | Re-screens with personal details removed and compares with run-to-run noise |
| Dashboard | Pipeline stats, shortlist, dark and light mode, Supabase login (email or GitHub) |

</details>

<details>
<summary><b>Architecture: how one candidate is screened</b></summary>

```mermaid
flowchart TD
    A["Resume PDF or GitHub profile"] --> B["Saved as queued"]
    B --> C["Worker claims it"]
    C --> D["LLM judges each requirement and must give a quote"]
    D --> E{"Is the quote in the source text?"}
    E -- "yes" --> F["Verdict kept"]
    E -- "no" --> G["Downgraded to not_shown"]
    F --> H["Code computes the score"]
    G --> H
    H --> I["Recruiter reviews and decides"]
```

</details>

<details>
<summary><b>Scoring rule</b></summary>

`score = 100 × Σ(weight × points) / Σ(weight)`

| Requirement type | Weight | | Verdict | Points |
|---|---|---|---|---|
| must | 3 | | met | 1 |
| nice | 1 | | partial | 0.5 |
| | | | not_shown | 0 |

Worked example: one must-have met (3 × 1) and one nice-to-have not shown (1 × 0) gives 100 × 3 / 4 = **75**.

</details>

<details>
<summary><b>Tech stack</b></summary>

| Layer | Technology |
|---|---|
| Backend | FastAPI, SQLAlchemy, Pydantic, PyMuPDF |
| Data and auth | Supabase (Postgres and Auth) |
| AI | Groq API |
| Infrastructure | Docker, Vercel, Render |

</details>

</details>

<details>
<summary><h3>🏢 Company Research Agent: researches any company and produces a PDF report</h3></summary>

A tool-calling agent that researches any company and produces a downloadable PDF report covering business model, leadership, competitors, valuation, news and risks.

- Agent uses web search, page reading and market-data tools
- FastAPI backend runs research as background jobs with status polling and cancellation
- Cited URLs are checked against tool results, so the report cannot contain invented links
- Live agent activity feed and saved report history

**Stack:** Python, LangChain, Groq, Tavily, yfinance, FastAPI, Pydantic, ReportLab

[Repository](https://github.com/Fahadqureshi0/Company-Research-Agent) · [Live demo](https://company-research-agent-sand.vercel.app/)

</details>

<details>
<summary><h3>🤖 HR Assistant RAG Chatbot: answers HR policy questions only from company documents</h3></summary>

- Every answer shows its source documents
- Country and policy-type filters, plus follow-up questions
- Questions it cannot answer are reported to HR instead of guessed

**Stack:** Python, LangChain, Groq, FAISS, HuggingFace Embeddings, FastAPI

[Repository](https://github.com/Fahadqureshi0/HR-Assistant-RAG-Chatbot)

</details>

<details>
<summary><h3>💬 Customer Reviews Sentiment Analysis: LSTM review classifier</h3></summary>

An LSTM model that classifies customer reviews as positive or negative, served through an API.

- FastAPI backend serving the model
- Fully containerized with Docker

**Stack:** Python, TensorFlow/Keras, FastAPI, Docker

[Repository](https://github.com/Fahadqureshi0/Customer-Reviews-Sentiment-Analysis)

</details>

<details>
<summary><h3>📉 Customer Churn Prediction API: churn model served as a REST API</h3></summary>

**Stack:** Python, Scikit-Learn, FastAPI

[Repository](https://github.com/Fahadqureshi0/Customer-Churn-Prediction-APIs)

</details>

---

## More Projects

| Project | Description | Stack | Links |
|---|---|---|---|
| AI Customer Support Intent Classifier | Classifies support queries by intent to help route tickets | Python, Scikit-Learn | [Repo](https://github.com/Fahadqureshi0/AI-Customer-Support-Intent-Classifier) · [Demo](https://ai-customer-support-intent-classifier-etcm8es7qjalwytm7yx494.streamlit.app/) |
| Job Recommendation System | Recommends job listings from a user's skills and profile | Python, Scikit-Learn | [Repo](https://github.com/Fahadqureshi0/Job-Recommendation-System) · [Demo](https://job-recommendation-system-p6arxjfvnvzxuhca2eues7.streamlit.app/) |
| Credit Card Fraud Detection | Fraud detection on a highly imbalanced dataset using resampling | Python, Scikit-Learn, Imbalanced-learn | [Repo](https://github.com/Fahadqureshi0/Credit-Fraud-Detection) · [Notebook](https://github.com/Fahadqureshi0/Credit-Fraud-Detection/blob/main/Credit_Card_Fraud_Detection.ipynb) |
| IMDB Reviews Sentiment Analysis | Classifies movie reviews with classic NLP techniques | Python, NLP, Scikit-Learn | [Repo](https://github.com/Fahadqureshi0/IMBD-Reviews-Sentiment-Analysis) |

---

## Technical Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,fastapi,docker,supabase,tensorflow,pytorch,mysql,postgres,git,github,vercel,vscode" alt="Skills" />
</p>

<details>
<summary><b>Full list by area</b></summary>

| Area | Tools |
|---|---|
| Languages | Python, SQL |
| Machine Learning | Scikit-Learn, TensorFlow, PyTorch, Pandas, NumPy, Imbalanced-learn |
| LLMs and RAG | LangChain, Groq, FAISS, HuggingFace Embeddings, tool-calling agents |
| Backend and APIs | FastAPI, Pydantic, REST |
| Data and Infrastructure | MySQL, Docker, Git, GitHub, Vercel, Supabase |

</details>

---

## GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Fahadqureshi0&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Fahadqureshi0&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />
</p>

---

## Education and Learning

```mermaid
timeline
    title Learning timeline
    2023 : Started B.S. Software Engineering
    July 2026 : Kaggle Intro to Machine Learning : Kaggle Python
    August 2026 : Kaggle Intro to Deep Learning
    October 2026 : Introduction to LangChain
```

- B.S. Software Engineering, The Islamia University of Bahawalpur
- Kaggle: Intro to Machine Learning, Intermediate Machine Learning, Deep Learning
- Introduction to LangChain

---

<div align="center">

Open to AI/ML engineering roles and internships. The best way to reach me is by [email](mailto:fahadqureshi.dev@gmail.com) or [LinkedIn](https://www.linkedin.com/in/fahad-qureshi-b85664444/).

</div>
