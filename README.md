<!-- ================= HEADER ================= -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50%:6d28d9,100%:ec4899&height=200&section=header&text=Vani%20Khaiwal&fontSize=58&fontColor=ffffff&fontAlignY=40" width="100%" alt="Vani Khaiwal"/>

  <h3>Software Development Engineer &nbsp;|&nbsp; Full-Stack &amp; Generative AI</h3>
</div>

<p align="center">
  <a href="https://github.com/vaanichoudhary">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=720&height=40&lines=Building+scalable+backends+%26+intelligent+products;RAG+%7C+LLMs+%7C+AI+Agents+%7C+Vector+Search;Zero+double-bookings+across+100+concurrent+requests;IBM-certified+in+Generative+AI+%26+AI+Agents" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vani-khaiwal-917aa1297/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://leetcode.com/u/vani_khaiwal/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
  <a href="mailto:vanichaudhary0150@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Open%20to-AI%20Developer%20Roles-22c55e?style=for-the-badge" alt="Open to work"/>
  <img src="https://komarev.com/ghpvc/?username=vaanichoudhary&label=Profile%20Views&color=8b5cf6&style=for-the-badge" alt="Profile views"/>
</p>

---

## 💫 About Me

I'm a **Software Development Engineer** who builds scalable backend and full-stack systems with **Python, FastAPI, Node.js, React and PostgreSQL**, with hands-on **Generative AI** expertise in **LLMs, RAG, LangChain and vector search**.

I'm strong in REST API design, concurrency control and database optimisation, and I like building systems that stay correct under pressure.

- 🏥 Currently shipping **healthcare platforms (HMS & RCM)** at **IUI Solutions**
- 🤖 Building **RAG pipelines and AI agents** that cut down hallucinations
- 🎓 **IBM-certified** in Generative AI and AI Agents
- 🎯 Looking for **AI-focused Developer roles** to build scalable, intelligent products

<p align="center">
  <img src="https://img.shields.io/badge/IBM-Certified%20in%20Generative%20AI-052FAD?style=flat-square&logo=ibm&logoColor=white" alt="IBM Generative AI"/>
  <img src="https://img.shields.io/badge/IBM-Certified%20in%20AI%20Agents-052FAD?style=flat-square&logo=ibm&logoColor=white" alt="IBM AI Agents"/>
</p>

---

## 💼 Experience

| Role | Where | When |
|:--|:--|:--|
| **Software Development Engineer** | IUI Solutions | Jul 2026 – Present |
| **Web Developer & AI Automation Associate** | The Neeti House | Jan 2026 – Jul 2026 |
| **Software Development Engineer Intern** | Notus | Jun 2025 – Dec 2025 |

<details open>
<summary><b>🏥 What I do at IUI Solutions</b></summary>
<br>

- Architected production-grade **billing, patient consent and audit modules** for a Hospital Information Management System handling sensitive clinical and financial data.
- Integrated **MinIO (S3-compatible)** object storage with access-controlled upload and retrieval of patient records.
- Engineered **tamper-proof audit trails** capturing every access and change to patient data, for end-to-end healthcare compliance.
- Built, tested and deployed **REST APIs across HMS and RCM systems**, shipping multiple client platforms to production.

</details>

<details>
<summary><b>⚡ Previously</b></summary>
<br>

**The Neeti House**
- Automated content workflows with **n8n + LLM APIs**, cutting production time by **~40–50%** across 3+ platforms.
- Built and deployed client websites end-to-end, and delivered funnel analytics and weekly growth reports.

**Notus**
- Built full-stack modules with **React, Node.js and PostgreSQL**; designed schemas and REST APIs that improved data retrieval performance.
- Resolved production bugs via log analysis and testing, and worked in agile sprints with Git code reviews.

</details>

**🎓 Education:** Bachelor of Computer Applications (BCA), Vidya Institute of Creative Teaching, Meerut &nbsp;·&nbsp; 2023 – 2026

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 HybridRAG-AI</h3>
      <p><b>Conversational AI Chatbot (RAG + Memory)</b><br>Multi-user RAG assistant that grounds LLM answers in your own documents to minimise hallucinations.</p>
      <ul>
        <li>Two-stage retrieval: <b>ChromaDB</b> vector search + <b>Cohere cross-encoder reranking</b></li>
        <li>Stateful multi-turn chat with <b>LangChain memory</b></li>
        <li>Real-time token streaming on <b>Groq</b></li>
        <li><b>JWT auth</b> + persistent history on Neon Postgres</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
        <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
      </p>
      <a href="https://github.com/vaanichoudhary/HybridRAG-AI">🔗 View repo</a>
    </td>
    <td width="50%" valign="top">
      <h3>🎟️ Seat-lock</h3>
      <p><b>High-Concurrency Event Ticketing Engine</b><br>Booking backend that stays correct under heavy concurrent load.</p>
      <ul>
        <li><b>Zero double-bookings</b> across 100 concurrent requests via <code>FOR UPDATE SKIP LOCKED</code></li>
        <li>TTL seat holds with background workers for auto-release</li>
        <li><b>Idempotent payment APIs</b> that prevent duplicate charges</li>
        <li><b>Transactional outbox</b>, JWT access/refresh, 3-tier RBAC</li>
        <li><b>82 pytest tests</b>, Dockerized, CI-ready</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
      </p>
      <a href="https://github.com/vaanichoudhary/Seat-lock">🔗 View repo</a>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Backend**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![JWT](https://img.shields.io/badge/JWT%20%2F%20OAuth2-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Generative AI**<br>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-8B5CF6?style=for-the-badge)
![AI Agents](https://img.shields.io/badge/AI_Agents-EC4899?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

**Databases, Cloud & DevOps**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2_%2F_S3-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**System Design & CS**<br>
`Concurrency Control` `Caching` `Idempotent APIs` `Transactional Outbox` `Distributed Systems` `Microservices` `RBAC` `DSA` `OOP` `DBMS`

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=vaanichoudhary&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---

<p align="center">
  Open to AI-focused Developer roles. Reach me on LinkedIn, LeetCode or email.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vani-khaiwal-917aa1297/"><img src="https://img.shields.io/badge/LinkedIn-Vani_Khaiwal-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:vanichaudhary0150@gmail.com"><img src="https://img.shields.io/badge/Email-vanichaudhary0150@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/vani_khaiwal/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=flat&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ec4899,50%:6d28d9,100%:0f172a&height=110&section=footer" width="100%" alt=""/>
