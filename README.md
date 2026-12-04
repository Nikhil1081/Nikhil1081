<h1 align="center">Nikhil Vankala</h1>

<p align="center">
  <b>AI/ML Engineer · Software Engineer · Generative AI & LLM Applications</b><br>
  <i>Turning LLM prototypes into systems that hold up in production.</i>
</p>

<p align="center">
  <a href="https://nikhil-portfolio-2026.web.app"><img src="https://img.shields.io/badge/Portfolio-C8FF5A?style=for-the-badge&logo=firebase&logoColor=black" /></a>
  <a href="https://linkedin.com/in/nikhil-vankala"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:nikhilvankala2004@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

<table>
<tr>
<td width="50%" valign="top">

### 👋 About
I'm finishing my **B.Tech in Computer Science and Business Systems** at GITAM (2027). I've completed three internships in AI/ML, Generative AI and enterprise banking technology.

📍 Bengaluru, India
🎓 CGPA 7.3
🔭 RAG · LLM pipelines · evals · full-stack AI

</td>
<td width="50%" valign="top">

### 🔭 Currently
- 🤝 Open to **AI/ML and software engineering roles**
- 🧩 Building **RAG systems and LLM pipelines**
- 🧪 Focused on **AI testing and validation**

### 🧭 How I work
- 📏 **Evals before features**: if I can't measure an answer, I can't improve it
- 🔍 **Retrieval before fine-tuning**: start cheap, go deeper when the numbers say so
- 🚀 **Ship with CI/CD**: Docker and GitHub Actions from day one

</td>
</tr>
</table>

---

## 🧠 Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,flask,pytorch,tensorflow,sklearn,pandas,docker,git,github,githubactions,firebase,gcp,aws,react,nextjs,ts,js,tailwind&theme=dark&perline=10" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square" />
  <img src="https://img.shields.io/badge/LiveKit-000000?style=flat-square&logo=livekit&logoColor=white" />
  <img src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" />
</p>

---

## 🗓️ Journey

```mermaid
timeline
    title Path to AI/ML Engineering
    2024 : AI program, IIT Kharagpur SpringFest : 3 end-to-end AI projects
    2025 : Generative AI intern, Infosys Springboard : Prompt pipelines and an LLM text classifier
    2026 : AI/ML intern, IBM SkillsBuild : 88% average accuracy across 5 datasets
         : AI/ML intern, JMR Infotech : LLM pipelines for enterprise banking
    2027 : B.Tech CSBS, GITAM : Next: AI/ML and software engineering roles
```

---

## 🚀 Projects

<table>
<tr>
<td width="50%" valign="top">

### 📚 Multimodal RAG Study Assistant
Answers questions from **PDFs, notes, handwritten images and diagrams** using semantic embeddings and vector search.

**Stack:** FastAPI · Gemini · ChromaDB · FAISS · React
**Result:** sub-500 ms query responses

[View on GitHub →](https://github.com/Nikhil1081)

</td>
<td width="50%" valign="top">

### 🎤 AI Voice Interview Platform
Asynchronous voice interviews with **recording, speech-to-text and LLM feedback reports**, plus an admin panel.

**Stack:** Flask · OpenAI · Railway
**Result:** 40% lower processing latency

[View on GitHub →](https://github.com/Nikhil1081)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎥 AuraClave
AI video meeting platform with **real-time multilingual subtitles** and AI-generated meeting notes.

**Stack:** React 19 · TypeScript · LiveKit · WebRTC · Groq · Firebase
**Status:** live on Firebase

[View on GitHub →](https://github.com/Nikhil1081/AuraClave)

</td>
<td width="50%" valign="top">

### 🗣️ J.A.R.V.I.S.
A **low-latency, voice-enabled AI assistant** with a FastAPI backend and Next.js frontend.

**Stack:** Next.js 15 · FastAPI · Groq · Web Speech API
**Status:** deployed on Firebase

[View on GitHub →](https://github.com/Nikhil1081)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📄 AI Resume & Portfolio Builder
An ATS-optimised resume, cover letter and portfolio generator using LLMs, with **PDF export** and CI/CD across 3 deployment platforms.

**Stack:** Flask · Docker · GCP Cloud Run · GitHub Actions · ReportLab

[View on GitHub →](https://github.com/Nikhil1081)

</td>
</tr>
</table>

---

## 🗺️ How a RAG request flows

```mermaid
flowchart LR
    U[🧑 User query] --> E[Embed]
    D[📄 PDFs · notes · images] --> C[Chunk + embed]
    C --> V[(🗂️ FAISS / ChromaDB)]
    E --> S{Semantic search}
    V --> S
    S --> R[Re-rank + context]
    R --> L[🤖 LLM · Gemini / Groq]
    L --> A[✅ Grounded answer]
```

---

## 📊 Measured impact

| Area | Result |
|---|---|
| Enterprise banking integration | 40% less integration time |
| RAG query accuracy | +35%, across 500+ test cases |
| Manual UAT effort | −50%, after converting 300+ test cases |
| Model accuracy (5 datasets) | 88% average |
| LLM hallucination rate | −30% through prompt workflow changes |
| Query response time | sub-500 ms on the RAG study assistant |

---

<div align="center">

### 💬 Let's build something

📬 [nikhilvankala2004@gmail.com](mailto:nikhilvankala2004@gmail.com) · 💼 [LinkedIn](https://linkedin.com/in/nikhil-vankala) · 🌐 [Portfolio](https://nikhil-portfolio-2026.web.app)

</div>
