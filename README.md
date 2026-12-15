<div align="center">

<img src="./nv-orbit.svg" alt="Nikhil Vankala · AI/ML and Software Engineering · Bengaluru, India" width="100%" />

**Open to AI/ML and software engineering roles**  
B.Tech in Computer Science and Business Systems · GITAM · Class of 2027

[![Portfolio](https://img.shields.io/badge/Portfolio-0B1514?style=for-the-badge&logo=firefoxbrowser&logoColor=C8FF5A)](https://nikhil-portfolio-2026.web.app) &nbsp; [![LinkedIn](https://img.shields.io/badge/LinkedIn-0B1514?style=for-the-badge&logoColor=C8FF5A)](https://linkedin.com/in/nikhil-vankala) &nbsp; [![Email](https://img.shields.io/badge/Email-0B1514?style=for-the-badge&logo=gmail&logoColor=C8FF5A)](mailto:nikhilvankala2004@gmail.com) &nbsp; [![Résumé (TXT)](https://img.shields.io/badge/R%C3%A9sum%C3%A9_TXT-0B1514?style=for-the-badge&logoColor=C8FF5A)](https://github.com/Nikhil1081/Nikhil1081/raw/refs/heads/main/Nikhil-Vankala.txt)

</div>

I’m Nikhil. I build AI tools for people who need to verify an answer. A student can trace an explanation back to a handwritten page. A banking reviewer can see why a case needs human attention.

## ![01](https://img.shields.io/badge/01-C8FF5A?style=for-the-badge) BankPilot AI

**[Try the browser demo](https://nikhil1081.github.io/BankPilot-AI/)** · [Explore the server code](https://github.com/Nikhil1081/BankPilot-AI) · [Read the tests](https://github.com/Nikhil1081/BankPilot-AI/blob/main/test_backend.py) · [CI runs](https://github.com/Nikhil1081/BankPilot-AI/actions)

Open a simulated banking case in the demo and compare the model’s risk score with the policy matches. The demo runs locally in your browser.

**When should an AI workflow stop?** I tested that question in BankPilot’s separate FastAPI server. If the privacy check escalates a case, no specialist receives it. A [regression test](https://github.com/Nikhil1081/BankPilot-AI/blob/main/test_backend.py) simulates that decision and checks that only the privacy agent ran.

<details>
<summary><strong>See the review workflow and model evaluation</strong></summary>

```mermaid
flowchart TD
    A[Select case fields and check policy] --> B{Privacy check}
    B -->|Escalate| H[Human review]
    B -->|Continue| C[Parallel specialist reviews]
    C --> D[Supervisor recommendation]
    D --> H
    H --> E[Decision log]
```

Support, fraud, identity and compliance agents review cases in parallel. Loan cases also receive a credit review. Mandatory policy flags block closure.

The logistic regression model trains on **1,800 simulated examples**. I use **600 held-out synthetic cases** to measure precision and recall. These tests cannot establish performance on real banking data.

</details>

## ![02](https://img.shields.io/badge/02-C8FF5A?style=for-the-badge) Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/multimodal_rag_chatbot"><img src="./study-card.svg" width="100%" alt="Multimodal Study Assistant repository" /></a>
<p>Ask a question about handwritten notes or diagrams and follow the citations back to the page.</p>
<sub>Gemini · FastAPI · React</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/LedgerLens"><img src="./ledger-card.svg" width="100%" alt="LedgerLens repository" /></a>
<p>Trace an unusual transaction to the policy page that explains why it was flagged.</p>
<sub>Spring Boot · PostgreSQL · pgvector</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/AuraClave"><img src="./aura-card.svg" width="100%" alt="AuraClave repository" /></a>
<p>Move from a team chat into a live video meeting in the same workspace.</p>
<sub>React · TypeScript · LiveKit</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Nikhil1081/voice-interview-app"><img src="./voice-card.svg" width="100%" alt="Voice Interview repository" /></a>
<p>Record answers to interview questions and replay submissions in a reviewer dashboard.</p>
<sub>Python · Flask · Browser audio</sub>
</td>
</tr>
</table>

**How I check retrieval** · In LedgerLens, I pair reference questions with expected policy pages. If an answer is wrong, I can first check whether the search returned the right page. [Evaluation design](https://github.com/Nikhil1081/LedgerLens#architecture)

## ![03](https://img.shields.io/badge/03-C8FF5A?style=for-the-badge) Experience

- **JMR Infotech · AI/ML Intern · 2026** — Worked on LLM pipelines for enterprise banking.
- **IBM SkillsBuild · AI/ML Intern · 2026** — Evaluated machine learning models across five datasets.
- **Infosys Springboard · Generative AI Intern · 2025** — Built prompt pipelines and an LLM text classifier.

## ![04](https://img.shields.io/badge/04-C8FF5A?style=for-the-badge) Tools I use

**AI & data** · Python, PyTorch, scikit-learn, SQL, FAISS, ChromaDB  
**Applications** · FastAPI, Spring Boot, React, TypeScript, PostgreSQL  
**Delivery** · Docker, GitHub Actions, Firebase, AWS

<details>
<summary><strong>More projects</strong></summary>

[J.A.R.V.I.S.](https://github.com/Nikhil1081/jarvis-ai-assistant) ([demo](https://jarvis-stark-assistant.web.app)) · [AI résumé builder](https://github.com/Nikhil1081/ai-resume-builder)

</details>

---

[Explore my repositories](https://github.com/Nikhil1081?tab=repositories) · [Get in touch](mailto:nikhilvankala2004@gmail.com)
