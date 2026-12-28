<div align="center">

<img src="assets/header.svg" width="100%" alt="Rajroushan Singh" />

<br/>

<img src="https://img.shields.io/badge/VIT_Pune-B.Tech_AI%20%26%20DS-0EA5E9?style=for-the-badge&labelColor=0A0F1E" />
<img src="https://img.shields.io/badge/CGPA-8.9%2F10-6366F1?style=for-the-badge&labelColor=0A0F1E" />
<img src="https://img.shields.io/badge/DSA-800%2B_Solved-0EA5E9?style=for-the-badge&labelColor=0A0F1E" />
<img src="https://img.shields.io/badge/AWS-Certified_Cloud_Consultant-6366F1?style=for-the-badge&labelColor=0A0F1E&logo=amazonaws&logoColor=white" />
<img src="https://komarev.com/ghpvc/?username=Rajroushan-Singh&style=for-the-badge&color=0EA5E9&labelColor=0A0F1E&label=VIEWS" />

<br/><br/>

<img src="assets/terminal.svg" width="90%" alt="Terminal intro" />

<br/><br/>

<img src="assets/skills.svg" width="100%" alt="Skills marquee" />

</div>

<br/>

<h2 align="center">🚀 Flagship Projects</h2>

<div align="center">
<table>
<tr>
<td><a href="https://github.com/Rajroushan-Singh/Helpdesk"><img src="assets/card-helpdesk.svg" width="460" alt="Helpdesk — Agentic AI IT Support" /></a></td>
<td><img src="assets/card-mediassist.svg" width="460" alt="MediAssist" /></td>
</tr>
<tr>
<td><img src="assets/card-iam.svg" width="460" alt="IAM Platform" /></td>
<td><img src="assets/card-ocr.svg" width="460" alt="Vehicle OCR Pipeline" /></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="assets/card-achievements.svg" width="460" alt="Achievements" /></td>
</tr>
</table>
</div>

<br/>

<h2 align="center">📈 Measured, Not Claimed</h2>

<div align="center">
<img src="assets/metrics.svg" width="90%" alt="Metrics" />
</div>

<br/>

<details>
<summary><b>🔎 MediAssist retrieval architecture</b></summary>

```mermaid
flowchart LR
    A[User Query] --> B[FAISS Top-10]
    B --> C[Cross-Encoder Rerank]
    C --> D[Best 4 Passages]
    D --> E[LLM: Groq / Gemini]
    E --> F[Safe Response]
    G[Safety & Consent Layer] -.-> E
```
</details>

<details>
<summary><b>🛡️ IAM refresh-token lifecycle</b></summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth API
    participant D as PostgreSQL
    C->>A: Login
    A->>D: Create session + refresh token
    A-->>C: JWT + refresh token
    C->>A: Refresh
    A->>D: Rotate token, invalidate old
    Note over A,D: Reused old token = replay detected, session revoked
    A-->>C: New JWT + new refresh token
```
</details>

<details>
<summary><b>🧭 Helpdesk five-agent architecture</b></summary>

Helpdesk combines a React frontend, a FastAPI backend, and a LangGraph workflow. Its five agents handle intake, clarification, policy knowledge, actions, and escalation. Sensitive mock actions can pause for administrator approval.

```mermaid
flowchart TD
    EMP[Employee] --> UI[React frontend]
    ADMIN[Administrator] --> UI
    SUPPORT[Support agent] --> UI
    UI --> API[FastAPI REST API<br/>JWT · SQLAlchemy]
    API --> INTAKE[Intake Agent]

    subgraph FLOW[LangGraph workflow]
      INTAKE --> CLARIFY[Clarification Agent]
      CLARIFY --> KNOWLEDGE[Knowledge Agent]
      KNOWLEDGE --> ACTION[Action Agent]
      ACTION --> ESCALATION[Escalation Agent]
      CLARIFY -. missing details .-> PAUSE[Checkpoint pause]
      PAUSE -. employee response .-> CLARIFY
      ACTION -. sensitive mock action .-> APPROVAL[Admin approval]
      APPROVAL --> ESCALATION
    end

    CLASSIFIER[scikit-learn classifier] -.-> INTAKE
    EXTRACTOR[Groq extraction] -.-> INTAKE
    POLICIES[15 IT policy documents] --> RETRIEVAL[Embeddings · FAISS · BM25 · reranking]
    RETRIEVAL --> KNOWLEDGE
    KNOWLEDGE -. grounded answer .-> GROQ[Groq answer generation]
    ESCALATION -->|handoff| QUEUE[Admin escalation queue]
    QUEUE --> HUMAN[Assigned support agent]
    ESCALATION -->|no handoff| COMPLETE[Ticket completed]
    API --> DB[(SQLite tickets and users)]
    FLOW --> CHECKPOINT[(SQLite workflow checkpoints)]
```

**Stack:** React, Vite, Tailwind CSS, Python, FastAPI, LangGraph, Groq, scikit-learn, Sentence Transformers, FAISS, BM25, SQLAlchemy, SQLite, and JWT.

**Project metrics:** 15 IT policies indexed into 421 chunks; a baseline LinearSVC classifier reported 73.47% test accuracy on 490 synthetic tickets across eight categories.

[View the Helpdesk repository](https://github.com/Rajroushan-Singh/Helpdesk)
</details>

<br/>

<h2 align="center">🐍 Contribution Snake</h2>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rajroushan-Singh/Rajroushan-Singh/output/github-snake-dark.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Rajroushan-Singh/Rajroushan-Singh/output/github-snake.svg" width="95%" />
</picture>
</div>

<br/>

<h2 align="center">📊 GitHub Stats</h2>

<div align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=Rajroushan-Singh&show_icons=true&hide_border=true&theme=tokyonight&title_color=38BDF8&icon_color=818CF8&ring_color=0EA5E9&bg_color=0A0F1E" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Rajroushan-Singh&layout=compact&hide_border=true&theme=tokyonight&title_color=38BDF8&langs_count=6&bg_color=0A0F1E" />
<br/>
<img src="https://streak-stats.demolab.com?user=Rajroushan-Singh&theme=tokyonight&hide_border=true&background=0A0F1E&ring=0EA5E9&fire=818CF8&currStreakLabel=38BDF8" />
<br/><br/>
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Rajroushan-Singh&theme=tokyo-night&hide_border=true" width="95%" />

<br/>

<h2 align="center">🤝 Let's Connect</h2>

<div align="center">
<a href="mailto:singhrajroushan09@gmail.com"><img src="https://img.shields.io/badge/Email-0EA5E9?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME"><img src="https://img.shields.io/badge/LinkedIn-6366F1?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://github.com/Rajroushan-Singh"><img src="https://img.shields.io/badge/GitHub-0A0F1E?style=for-the-badge&logo=github&logoColor=white" /></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,100:0EA5E9&height=110&section=footer&text=Thanks%20for%20stopping%20by&fontSize=18&fontColor=F8FAFC&fontAlignY=70" width="100%" />
</div>
