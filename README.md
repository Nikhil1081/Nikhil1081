<div align="center">

<img src="./banner-animated.svg" alt="Nikhil Vankala · AI/ML and Software Engineering" width="100%" />

**Bengaluru, India · B.Tech CSBS at GITAM, 2027 · Open to AI/ML and software engineering roles**

[Portfolio](https://nikhil-portfolio-2026.web.app) · [LinkedIn](https://linkedin.com/in/nikhil-vankala) · [Email](mailto:nikhilvankala2004@gmail.com) · [Download résumé (TXT)](https://github.com/Nikhil1081/Nikhil1081/raw/refs/heads/main/Nikhil-Vankala.txt)

</div>

I build AI tools that let people check the reasoning behind a result. In my study assistant, students can trace an answer to their notes. In BankPilot, reviewers can see which policy triggered an escalation.

## Featured projects

| Project | What you can explore | Built with |
| --- | --- | --- |
| **[BankPilot AI](https://github.com/Nikhil1081/BankPilot-AI)** | Review synthetic banking cases in the [browser demo](https://nikhil1081.github.io/BankPilot-AI/). The separate server prototype coordinates specialist agents and logs human decisions. | FastAPI, SQLite, JavaScript |
| **[Multimodal Study Assistant](https://github.com/Nikhil1081/multimodal_rag_chatbot)** | Ask questions across PDFs, handwritten notes and diagrams, then follow citations back to the material. | FastAPI, Gemini, React |
| **[LedgerLens](https://github.com/Nikhil1081/LedgerLens)** | Explore a banking prototype that connects unusual transactions to relevant pages in policy documents. | Spring Boot, PostgreSQL, pgvector |
| **[AuraClave](https://github.com/Nikhil1081/AuraClave)** | Bring team chat and video meetings into one workspace. | React, TypeScript, LiveKit |

**More projects** · [Voice interview recording and playback](https://github.com/Nikhil1081/voice-interview-app) · [J.A.R.V.I.S.](https://github.com/Nikhil1081/jarvis-ai-assistant) ([demo](https://jarvis-stark-assistant.web.app)) · [AI résumé builder](https://github.com/Nikhil1081/ai-resume-builder)

## Experience

- **JMR Infotech · AI/ML Intern · 2026** — Worked on LLM pipelines for enterprise banking.
- **IBM SkillsBuild · AI/ML Intern · 2026** — Evaluated machine learning models across five datasets.
- **Infosys Springboard · Generative AI Intern · 2025** — Built prompt pipelines and an LLM text classifier.

## How I evaluate my work

**BankPilot AI** uses 1,800 simulated examples for training and 600 held-out cases for measuring precision and recall. These results describe synthetic cases only. [Test code](https://github.com/Nikhil1081/BankPilot-AI/blob/main/test_backend.py) · [Workflow runs](https://github.com/Nikhil1081/BankPilot-AI/actions)

**LedgerLens** defines a retrieval test to check whether retrieval returns the expected policy page for a reference question. That lets me investigate missing evidence separately from errors in the generated answer. [Evaluation design](https://github.com/Nikhil1081/LedgerLens/blob/main/README.md)

## Tools I use

**AI & data** · Python, PyTorch, scikit-learn, SQL, FAISS, ChromaDB  
**Applications** · FastAPI, Spring Boot, React, TypeScript, PostgreSQL  
**Delivery** · Docker, GitHub Actions, Firebase, AWS

## Inside BankPilot’s server prototype

```mermaid
flowchart TD
    A[Case and policy checks] --> B{Privacy review}
    B -->|Escalate| H[Human review]
    B -->|Continue| C[Parallel specialist reviews]
    C --> D[Supervisor recommendation]
    D --> H
    H --> E[Decision log]
```

[Explore my repositories](https://github.com/Nikhil1081?tab=repositories) · [Get in touch](mailto:nikhilvankala2004@gmail.com)

