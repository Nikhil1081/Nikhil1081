<div align="center">

<img src="./assets/hero.svg" alt="Nikhil Vankala · Founder of AuraClave · AI/ML and Software Engineering" width="100%" />

<br/>

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-080e10?style=for-the-badge&logo=firefoxbrowser&logoColor=C8FF5A)](https://nikhil-portfolio-2026.web.app)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-080e10?style=for-the-badge&logo=linkedin&logoColor=C8FF5A)](https://linkedin.com/in/nikhil-vankala)
[![Email](https://img.shields.io/badge/EMAIL-080e10?style=for-the-badge&logo=gmail&logoColor=C8FF5A)](mailto:nikhilvankala2004@gmail.com)
[![Résumé](https://img.shields.io/badge/R%C3%89SUM%C3%89_PDF-C8FF5A?style=for-the-badge&logo=adobeacrobatreader&logoColor=080e10)](https://github.com/Nikhil1081/Nikhil1081/blob/main/Nikhil-Vankala-Resume.pdf)

<br/>

<img src="./assets/terminal.svg" alt="Terminal intro: Nikhil Vankala, founder of AuraClave, building verifiable AI for banking, retrieval and human review" width="100%" />

</div>

<br/>

> **I build AI that shows its work.** A student can trace an answer back to a handwritten page. A banking reviewer can see exactly why a case needs a human. If a system can't explain itself, it shouldn't make the call alone.

<br/>

## ![01](https://img.shields.io/badge/01-C8FF5A?style=for-the-badge) &nbsp;At a glance

<table>
<tr>
<td width="25%" align="center"><h3>🏢</h3><b>Founder & CEO</b><br/><sub><a href="https://aura-clave.vercel.app">AuraClave</a></sub></td>
<td width="25%" align="center"><h3>🏦</h3><b>Banking AI</b><br/><sub>BankPilot · LedgerLens</sub></td>
<td width="25%" align="center"><h3>🧪</h3><b>4 internships</b><br/><sub>JMR · IBM · Infosys · SkillWinner</sub></td>
<td width="25%" align="center"><h3>🎓</h3><b>B.Tech CSBS</b><br/><sub>GITAM · 2027</sub></td>
</tr>
</table>

## ![02](https://img.shields.io/badge/02-C8FF5A?style=for-the-badge) &nbsp;Flagship · BankPilot AI

[![Live demo](https://img.shields.io/badge/▶_TRY_THE_DEMO-C8FF5A?style=for-the-badge&logoColor=080e10)](https://nikhil1081.github.io/BankPilot-AI/)
[![Code](https://img.shields.io/badge/SERVER_CODE-080e10?style=for-the-badge&logo=github&logoColor=C8FF5A)](https://github.com/Nikhil1081/BankPilot-AI)
[![Tests](https://img.shields.io/badge/TESTS-080e10?style=for-the-badge&logo=pytest&logoColor=C8FF5A)](https://github.com/Nikhil1081/BankPilot-AI/blob/main/test_backend.py)
[![CI](https://img.shields.io/badge/CI_RUNS-080e10?style=for-the-badge&logo=githubactions&logoColor=C8FF5A)](https://github.com/Nikhil1081/BankPilot-AI/actions)

A banking operations simulator: open a synthetic case, compare the model's risk score with the policy matches, and watch it route to the right reviewer. The demo runs entirely in your browser.

**The question I tested: when should an AI workflow stop?** In BankPilot's FastAPI server, if the privacy check escalates a case, no specialist agent ever receives it. A [regression test](https://github.com/Nikhil1081/BankPilot-AI/blob/main/test_backend.py) simulates that decision and asserts that only the privacy agent ran.

```mermaid
flowchart LR
    A[Case + policy check] --> B{Privacy check}
    B -->|Escalate| H[👤 Human review]
    B -->|Continue| C[Fraud · Identity · Compliance · Support]
    C -->|Loan cases| L[Credit review]
    C --> D[Supervisor recommendation]
    L --> D
    D --> H
    H --> E[(Decision log)]
    style H fill:#c8ff5a,color:#080e10,stroke:#c8ff5a
    style B fill:#0c1a16,color:#f6f8ef,stroke:#c8ff5a
```

<details>
<summary><b>Model evaluation, and what it can't tell you</b></summary>
<br/>

- Logistic regression trained on **1,800 simulated examples**
- Precision and recall measured on **600 held-out synthetic cases**
- Mandatory policy flags block case closure regardless of model score
- ⚠️ These numbers come from synthetic data. They do **not** establish performance on real banking data.

</details>

## ![03](https://img.shields.io/badge/03-C8FF5A?style=for-the-badge) &nbsp;Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/AuraClave"><img src="./assets/aura-card.svg" width="100%" alt="AuraClave" /></a>
<p><b>AuraClave</b> · <i>my startup</i> · <a href="https://aura-clave.vercel.app">live ↗</a><br/>Move from a team chat into a live video meeting without leaving the workspace.</p>
<sub><code>React</code> <code>TypeScript</code> <code>LiveKit</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/LedgerLens"><img src="./assets/ledger-card.svg" width="100%" alt="LedgerLens" /></a>
<p><b>LedgerLens</b><br/>Trace an unusual transaction to the policy page that explains why it was flagged.</p>
<sub><code>Spring Boot</code> <code>PostgreSQL</code> <code>pgvector</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/multimodal_rag_chatbot"><img src="./assets/study-card.svg" width="100%" alt="Multimodal Study Assistant" /></a>
<p><b>Multimodal Study Assistant</b><br/>Ask about handwritten notes or diagrams and follow the citations back to the page.</p>
<sub><code>Gemini</code> <code>FastAPI</code> <code>React</code> <code>ChromaDB</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/voice-interview-app"><img src="./assets/voice-card.svg" width="100%" alt="Voice Interview App" /></a>
<p><b>Voice Interview App</b><br/>Record answers to interview questions and replay them in a reviewer dashboard.</p>
<sub><code>Python</code> <code>Flask</code> <code>Browser audio</code></sub>
</td>
</tr>
</table>

> **How I check retrieval:** in LedgerLens I pair reference questions with the policy pages they should hit. When an answer is wrong, I first check whether search returned the right page, so I know if it's a retrieval bug or a generation bug. → [Evaluation design](https://github.com/Nikhil1081/LedgerLens#architecture)

<details>
<summary><b>More things I've built</b></summary>
<br/>

| Project | What it does | Stack |
|:--|:--|:--|
| [J.A.R.V.I.S.](https://github.com/Nikhil1081/jarvis-ai-assistant) · [demo](https://jarvis-stark-assistant.web.app) | Voice AI assistant with low-latency LLM responses | Next.js · FastAPI · Groq |
| [Zephyr Pay](https://github.com/Nikhil1081/zephyr-pay-assistant) | Payment & commerce assistant with offline RAG | FastAPI · Groq · SQLite |
| [JMR CRM](https://github.com/Nikhil1081/jmr-crm-backend) | BFSI sales-pipeline CRM portal | FastAPI · SQLite · Groq |
| [Indian Railways Enquiry](https://github.com/Nikhil1081/Indian-Railways-Passenger-Reservation-Enquiry) | PNR, seat availability, fares, 13 languages, AI chatbot | JavaScript |
| [WardrobeIQ](https://github.com/Nikhil1081/wardrobeiq-integrated) · [demo](https://wardrobeiq-integrated.vercel.app) | AI wardrobe app | TypeScript |
| [AI Résumé Builder](https://github.com/Nikhil1081/ai-resume-builder) | Résumé & portfolio generator | Flask · OpenAI |

</details>

## ![04](https://img.shields.io/badge/04-C8FF5A?style=for-the-badge) &nbsp;Experience

| | Role | What I did |
|:--|:--|:--|
| **JMR Infotech** · 2026 | AI/ML Intern | Worked on LLM pipelines for enterprise banking |
| **IBM SkillsBuild** · 2026 | AI/ML Intern | Evaluated machine learning models across five datasets |
| **Infosys Springboard** · 2025 | Generative AI Intern | Built prompt pipelines and an LLM text classifier |
| **SkillWinner (IIT Kharagpur SpringFest)** · 2024 | AI Intern | 160-hour AI program, three end-to-end projects |

## ![05](https://img.shields.io/badge/05-C8FF5A?style=for-the-badge) &nbsp;Stack

<table>
<tr><td><b>AI & data</b></td><td>
<img src="https://img.shields.io/badge/Python-0c1a16?style=flat-square&logo=python&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/PyTorch-0c1a16?style=flat-square&logo=pytorch&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/scikit--learn-0c1a16?style=flat-square&logo=scikitlearn&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/SQL-0c1a16?style=flat-square&logo=databricks&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/FAISS-0c1a16?style=flat-square&logo=meta&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/ChromaDB-0c1a16?style=flat-square&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/Gemini-0c1a16?style=flat-square&logo=googlegemini&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/Groq-0c1a16?style=flat-square&logoColor=C8FF5A" />
</td></tr>
<tr><td><b>Applications</b></td><td>
<img src="https://img.shields.io/badge/FastAPI-0c1a16?style=flat-square&logo=fastapi&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/Spring_Boot-0c1a16?style=flat-square&logo=springboot&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/React-0c1a16?style=flat-square&logo=react&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/TypeScript-0c1a16?style=flat-square&logo=typescript&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/Next.js-0c1a16?style=flat-square&logo=nextdotjs&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/PostgreSQL-0c1a16?style=flat-square&logo=postgresql&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/LiveKit-0c1a16?style=flat-square&logoColor=C8FF5A" />
</td></tr>
<tr><td><b>Delivery</b></td><td>
<img src="https://img.shields.io/badge/Docker-0c1a16?style=flat-square&logo=docker&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/GitHub_Actions-0c1a16?style=flat-square&logo=githubactions&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/Firebase-0c1a16?style=flat-square&logo=firebase&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/Vercel-0c1a16?style=flat-square&logo=vercel&logoColor=C8FF5A" />
<img src="https://img.shields.io/badge/AWS-0c1a16?style=flat-square&logo=amazonwebservices&logoColor=C8FF5A" />
</td></tr>
</table>

## ![06](https://img.shields.io/badge/06-C8FF5A?style=for-the-badge) &nbsp;Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Nikhil1081&theme=dark&background=080e10&border=1f3a2e&ring=C8FF5A&fire=C8FF5A&currStreakNum=F6F8EF&sideNums=F6F8EF&currStreakLabel=C8FF5A&sideLabels=9FB8AE&dates=56706A&hide_border=false&border_radius=18" width="100%" alt="GitHub streak for Nikhil1081" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nikhil1081/Nikhil1081/output/snake.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Nikhil1081/Nikhil1081/output/snake-light.svg" />
  <img alt="Contribution grid eaten by a snake" src="https://raw.githubusercontent.com/Nikhil1081/Nikhil1081/output/snake.svg" width="100%" />
</picture>

</div>

---

<div align="center">

**Hiring for AI/ML, software engineering or banking AI? Let's talk.**

[![Email me](https://img.shields.io/badge/nikhilvankala2004@gmail.com-C8FF5A?style=for-the-badge&logo=gmail&logoColor=080e10)](mailto:nikhilvankala2004@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect-080e10?style=for-the-badge&logo=linkedin&logoColor=C8FF5A)](https://linkedin.com/in/nikhil-vankala)

<sub>![Profile views](https://komarev.com/ghpvc/?username=Nikhil1081&color=0c1a16&style=flat-square&label=profile+views)</sub>

</div>
