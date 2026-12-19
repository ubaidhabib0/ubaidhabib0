<div align="center">

<img src="./assets/ubix-profile-header.svg" alt="Ubaid Habib — Full-stack development and applied AI" width="100%" />

# Ubaid Habib · Ubaid Ullah

**Full-Stack Developer | Applied AI & Developer Tools | Founder of UBIX**

Software Engineering · Abbottabad University of Science and Technology

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-176B54?style=for-the-badge&logo=vercel&logoColor=white)](https://ubaid-habib.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ubaidhabib0/)
[![UBIX](https://img.shields.io/badge/UBIX-334155?style=for-the-badge)](https://ubix-studio.vercel.app/)

</div>

## Engineering profile

I build software at the intersection of **full-stack engineering, developer intelligence and applied AI**. My work connects responsive interfaces with Python services, relational data and source-grounded retrieval.

Currently developing **DevGuard AI** as my final-year project and building developer tools under **UBIX — Unified Business Integration eXpress**.

## Selected engineering work

### RepoMind AI — Repository intelligence

[![Live demo](https://img.shields.io/badge/Live_demo-176B54?style=flat-square&logo=vercel&logoColor=white)](https://ubix-repomind-ai.vercel.app/)
[![Source](https://img.shields.io/badge/Source_code-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/ubaidhabib0/ubix-repomind-ai)
[![API](https://img.shields.io/badge/API_docs-007F73?style=flat-square&logo=fastapi&logoColor=white)](https://ubix-repomind-ai.onrender.com/docs)

A developer workspace for exploring public GitHub repositories and asking questions grounded in source evidence.

- **Retrieval:** bounded source selection, embeddings and optional pgvector cosine-distance reranking.
- **Identity:** GitHub OAuth and signed session cookies.
- **Reliability:** caching, request budgets, provider deadlines and evidence-only fallback.
- **Delivery:** Next.js / TypeScript frontend, FastAPI backend and PostgreSQL.

```mermaid
flowchart LR
    A[Next.js dashboard] --> B[FastAPI]
    B --> C[GitHub REST API]
    B --> D[Source retrieval]
    D --> E[(PostgreSQL + pgvector)]
    D --> F[AI provider]
    F --> G[Answer + source links]
    D --> G
```

[Explore the case study](https://ubaid-habib.vercel.app/#repomind)

### DevGuard AI — Security engineering

[![Live demo](https://img.shields.io/badge/Live_demo-176B54?style=flat-square&logo=vercel&logoColor=white)](https://devguard-ai-frontend-seven.vercel.app/)
![Final year project](https://img.shields.io/badge/Final_year_project-475569?style=flat-square)

A security workspace for code assessments, website review and suspicious-link investigation. Findings support investigation rather than guarantee safety.

**Architecture:** Next.js dashboard · FastAPI services · PostgreSQL

[Frontend](https://github.com/ubaidhabib0/devguard-ai-frontend) · [Backend](https://github.com/ubaidhabib0/devguard-ai-backend) · [Database](https://github.com/ubaidhabib0/devguard-ai-database) · [Case study](https://ubaid-habib.vercel.app/#devguard)

### Shield AI — Privacy-first security screening

[Live development web app](https://ubix-shield-web.onrender.com/) · [Source code](https://github.com/ubaidhabib0/shield-ai) · [API docs](https://ubix-shield-api-h2b6.onrender.com/docs)

A Flutter and FastAPI project for explainable URL and message screening, with offline capabilities and optional hosted services.

### UBIX — Technology studio

The technology brand behind my engineering projects, with a Next.js showcase for ongoing work.

[Website](https://ubix-studio.vercel.app/) · [Repository](https://github.com/ubaidhabib0/UBIX)

---

## Technical toolkit

| Area | Technologies |
| :--- | :--- |
| Web engineering | React · Next.js · TypeScript · JavaScript · Bootstrap · MERN · MEAN |
| Backend | Python · FastAPI · Node.js · Express · REST APIs |
| Data | PostgreSQL · pgvector · MySQL · MongoDB · Redis · SQL |
| Applied AI | RAG · CAG · Embeddings · Vector search · Agentic systems |
| Mobile | React Native · Flutter |
| Languages | Python · JavaScript · Java · C · C++ |
| Delivery | Git · GitHub Actions · Docker · Postman · Vercel · Render |

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-007F73?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## How I approach engineering

- **Architecture:** separate concerns, define clear interfaces and keep data flows understandable.
- **AI reliability:** ground answers in evidence, expose limitations and design useful fallbacks.
- **Quality:** use automated checks, responsive testing and maintainable version history.
- **Delivery:** document setup, deployment and practical constraints.

---

<div align="center">

**Let's build software that is useful, reliable and thoughtfully engineered.**

[Explore my portfolio](https://ubaid-habib.vercel.app/) · [Get in touch](https://ubaid-habib.vercel.app/#contact) · [Connect on LinkedIn](https://www.linkedin.com/in/ubaidhabib0/)

<sub>UBIX · Unified Business Integration eXpress</sub>

</div>
