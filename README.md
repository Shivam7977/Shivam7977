<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:38bdf8&height=220&section=header&text=Shivam%20Pandey&fontSize=56&fontColor=ffffff&fontAlignY=40&animation=fadeIn&desc=Final-year%20B.E.%20CSE%20(AI%2FML)&descSize=20&descAlignY=62" width="100%" alt="Shivam Pandey"/>

<a href="https://github.com/Shivam7977">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=520&lines=AI+%2F+ML+Engineer;Retrieval+pipelines+and+RAG+systems;Model+development+and+evaluation;Backend+APIs+and+full-stack+products" alt="Typing intro"/>
</a>

<br/>

![Open to Work](https://img.shields.io/badge/Open%20to-Internships%20%26%20Entry%20Roles-22c55e?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

<br/>

## About

- Final-year B.E. CSE (AI/ML) student
- I build AI/ML-powered applications, from model development and retrieval pipelines to backend APIs and usable web products
- Open to internships and entry-level opportunities in AI/ML and full-stack development

## Currently

- Strengthening project reliability through automated testing and model evaluation
- Improving the mobile-first frontend of DocQuery
- Deepening my knowledge of Deep Learning and ML systems

---

## Featured Projects

<table>
<tr>
<td>

### Fund Flow
**Catch suspicious transactions with an ML ensemble and fund-flow graph patterns, and see why each one was flagged.**

A full-stack fraud detection app for Indian payment rails (UPI, NEFT, ATM, NACH). Check one transaction or upload a CSV, get a FRAUD, REVIEW or NORMAL risk level with the top reasons, and see the flagged transactions as a network graph. Guest mode lets you try everything without signing up.

<img src="https://skillicons.dev/icons?i=py,fastapi,postgres,sklearn&theme=dark" alt="Fund Flow stack"/>
<br/>
<img src="https://img.shields.io/badge/XGBoost-FF6600?style=flat-square" alt="XGBoost"/> <img src="https://img.shields.io/badge/NetworkX-4B8BBE?style=flat-square" alt="NetworkX"/> <img src="https://img.shields.io/badge/TreeSHAP-7C3AED?style=flat-square" alt="TreeSHAP"/> <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render"/>

- **Detection:** Combines an Isolation Forest, two XGBoost models, and NetworkX-based graph patterns (round-trip, structuring, fan-out, fan-in, checked in 24-hour windows) into one FRAUD, REVIEW or NORMAL risk level.
- **Explainability:** TreeSHAP explains the XGBoost predictions with the top five reasons per flag in plain English, and graph-pattern signals are surfaced separately.
- **Evaluation:** A leakage audit improved evaluation reliability. Held-out results: F1 0.89 and PR-AUC 0.95 on PaySim, using a tune and hold-out split with bootstrap intervals.
- **Product:** Single, batch and CSV scoring with automatic column mapping, background jobs, an interactive fund-flow graph, PDF investigation reports, searchable upload history, and email-code, Google or guest sign-in.
- **Trade-off:** PaySim is synthetic, and graph patterns are tested on injected scenarios, so these results show the method rather than production performance.

<a href="https://fraudfindergraph-e14t.onrender.com"><img src="https://img.shields.io/badge/Live%20Demo-Guest%20Mode-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Live demo"/></a>
<a href="https://github.com/Shivam7977/fund-flow-fraud"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github" alt="Repo"/></a>

</td>
</tr>
</table>

<table>
<tr>
<td>

### DocQuery
**Ask questions about your PDFs and get answers that cite the exact page.**

A full-stack RAG app. Upload PDFs, ask in plain language, and read a streamed answer with its source file and page. It runs entirely on your machine with Ollama and PostgreSQL, and hosted providers are optional.

<img src="https://skillicons.dev/icons?i=py,fastapi,postgres,docker&theme=dark" alt="DocQuery stack"/>
<br/>
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square" alt="pgvector"/> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square" alt="Ollama"/> <img src="https://img.shields.io/badge/Sentence%20Transformers-FF6F00?style=flat-square" alt="Sentence Transformers"/> <img src="https://img.shields.io/badge/BM25%20%2B%20RRF-0EA5E9?style=flat-square" alt="BM25 and RRF"/>

- **Retrieval:** Hybrid retrieval (vector + BM25, fused with Reciprocal Rank Fusion and reranked): 90.0% strict Recall@5 on a 30-question evaluation, up from 76.7% for dense-only search.
- **Ingestion:** Per-page text and headings with an OCR fallback for scanned pages, table extraction, figure and chart descriptions from a vision model, and heading-aware chunking stored in pgvector.
- **Answers:** Streams answers with source-file and page-level citations. Follow-up questions are rewritten using chat context, questions are routed by type (specific, section, summary, comparison), and weak matches reply "not found" instead of guessing.
- **Engineering:** Chat-level isolation, guest chats bound to a credential, upload rate limits, and figure processing with per-figure timeouts and caps so it cannot stall an upload.
- **Privacy by default:** Document processing, embeddings, retrieval, and Ollama inference run locally. Hosted providers (Groq, Mistral) are optional, and Google sign-in and email use external services.

<a href="https://github.com/Shivam7977/DocQuery"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github" alt="Repo"/></a>
<img src="https://img.shields.io/badge/Local--First-Ollama%20%2B%20pgvector-22c55e?style=for-the-badge" alt="Local-first"/>

</td>
</tr>
</table>

<table>
<tr>
<td>

### SkillBridge
**Turn a career goal into a personalised learning roadmap, real projects, and a resume and portfolio that build themselves.**

A full-stack career platform for students and self-taught developers. You enter your skills and goal, an LLM generates a stage-by-stage roadmap, and the work you do along the way (projects, certificates, GitHub repos) feeds your resume, portfolio, XP and leaderboard rank.

<img src="https://skillicons.dev/icons?i=py,flask,mongodb,githubactions&theme=dark" alt="SkillBridge stack"/>
<br/>
<img src="https://img.shields.io/badge/Groq-LLM-F55036?style=flat-square" alt="Groq"/> <img src="https://img.shields.io/badge/APScheduler-background_jobs-5A6B7D?style=flat-square" alt="APScheduler"/> <img src="https://img.shields.io/badge/Gunicorn-WSGI-499848?style=flat-square" alt="Gunicorn"/> <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render"/>

- **Roadmaps:** Personalized roadmaps built from your profile, resume, and projects, with learning resources and a project idea for every stage. Only an allow-list of fields reaches the LLM, and saved roadmaps are never sent.
- **Career tools:** An AI chatbot, mock interviews that adapt to your scores, an 18-template resume builder with a print-ready PDF view, and a portfolio builder.
- **Projects and community:** Project version uploads, GitHub import, communities, and direct messages.
- **Gamification:** XP, 5 levels, daily streaks, a weekly leaderboard, and admin-approved project versions, backed by an atomic XP ledger so an approval cannot pay twice.
- **Quality:** CI that runs 34 Python tests and 33 browser-side validation checks on every push.
- **Scope:** Focused on career roadmaps, resume, and portfolio, not a job board.

<a href="https://skillbridge-platform-bszo.onrender.com/"><img src="https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Live demo"/></a>
<a href="https://github.com/Shivam7977/SkillBridge-Platform"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github" alt="Repo"/></a>

</td>
</tr>
</table>

---

## Skills & Tools

<div align="center">

**Languages**

![icons](https://skillicons.dev/icons?i=py,js,html,css&theme=dark)

![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend**

![icons](https://skillicons.dev/icons?i=html,css,js,tailwind&theme=dark)

![Jinja2](https://img.shields.io/badge/Jinja2-B41717?style=flat-square&logo=jinja&logoColor=white)

**Backend & Databases**

![icons](https://skillicons.dev/icons?i=flask,fastapi,postgres,mongodb&theme=dark)

![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)

**AI / ML & RAG**

![icons](https://skillicons.dev/icons?i=sklearn,pandas,numpy&theme=dark)

![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=flat-square) ![NetworkX](https://img.shields.io/badge/NetworkX-4B8BBE?style=flat-square) ![TreeSHAP](https://img.shields.io/badge/TreeSHAP-7C3AED?style=flat-square) ![Sentence Transformers](https://img.shields.io/badge/Sentence%20Transformers-FF6F00?style=flat-square) ![BM25 + RRF](https://img.shields.io/badge/BM25%20%2B%20RRF-0EA5E9?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square) ![Groq LLM](https://img.shields.io/badge/Groq%20LLM-F55036?style=flat-square)

**Testing, DevOps & Tools**

![icons](https://skillicons.dev/icons?i=githubactions,docker,git,github&theme=dark)

![unittest](https://img.shields.io/badge/unittest-3776AB?style=flat-square&logo=python&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=white)

</div>

---

## GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com/?user=Shivam7977&theme=dark&background=0D1117&hide_border=true&border_radius=12&ring=39D353&fire=39D353&currStreakNum=E6EDF3&sideNums=39D353&currStreakLabel=39D353&sideLabels=E6EDF3&dates=8B949E" alt="GitHub streak"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Shivam7977&bg_color=0D1117&color=39D353&line=39D353&point=E6EDF3&area=true&area_color=39D353&hide_border=true&title_color=39D353" width="100%" alt="Contribution activity graph"/>

</div>

---

## Connect

<div align="center">

<a href="https://shivam-pandey-ai.netlify.app/"><img src="https://img.shields.io/badge/PORTFOLIO-VISIT-0f172a?style=for-the-badge&labelColor=334155" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/shivam-rajesh-pandey/"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0077B5?style=for-the-badge&labelColor=334155" alt="LinkedIn"/></a>
<a href="mailto:shivamrajeshpandey9136@gmail.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=334155" alt="Email"/></a>
<a href="assets/Shivam_Pandey_Resume.pdf"><img src="https://img.shields.io/badge/RESUME-DOWNLOAD-E11D48?style=for-the-badge&labelColor=334155" alt="Resume"/></a>

<br/>

Found a bug or have feedback? Open an issue on the relevant repo.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,50:1e3a8a,100:0f172a&height=120&section=footer" width="100%" alt="footer"/>

</div>
