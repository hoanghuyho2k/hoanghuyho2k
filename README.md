# Hi, I'm Huy Ho 👋

### Software Developer · Melbourne, Australia

**Master of Information Technology (Software Development)** graduate from Swinburne University, with commercial backend experience at **Focus Bear**. I build reliable APIs and the parts around them: data models, authentication, background jobs, automated tests and deployment.

📫 [hohoanghuy2k@gmail.com](mailto:hohoanghuy2k@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/huyho27) · 🟢 Open to graduate and junior backend / software developer roles

---

## ⭐ Featured project: TaskFlow

**[Live demo](https://taskflow-8ryh.onrender.com)** · **[Source](https://github.com/hoanghuyho2k/TaskFlow)** · **[API docs](https://taskflow-8ryh.onrender.com/swagger-ui/index.html)**

A production-style project and task management app: a **Java 21 / Spring Boot** REST API with **PostgreSQL** and a responsive web UI, deployed with Docker on Render + Neon.

- **Security:** JWT access tokens and **rotating refresh tokens with reuse detection**, bcrypt hashing, per-user data isolation, and **rate limiting** on auth endpoints
- **Correctness under concurrency:** **optimistic locking** (409 on stale writes) and row-locked token rotation, each proven by a concurrent integration test
- **Data:** Flyway-versioned schema validated by Hibernate at startup, plus database-level constraints
- **Quality:** 119 automated tests against real PostgreSQL via **Testcontainers**, and GitHub Actions CI building a non-root Docker image

> The free demo server sleeps when idle, so the first request can take up to a minute.

## 💼 Experience

**Backend Developer Intern, Focus Bear** · *Mar 2026 – Jun 2026* · TypeScript, NestJS, PostgreSQL, Redis, BullMQ, AWS

- Refactored Auth0 onboarding into **idempotent BullMQ background jobs** with automated tests
- Implemented join-code business logic across 4 states (active, expired, depleted, deactivated) with edge-case tests
- Investigated API latency with **CloudWatch and Sentry**, tracing slow requests to Auth0 cache misses (~1.3–1.6 s vs ~0.2–0.3 s cached)
- Integrated and troubleshot **Auth0, Stripe and RevenueCat** across authentication, billing and user-sync flows

## 🧩 Other projects

| Project | What it is | My role | Stack |
| --- | --- | --- | --- |
| 🚦 [Traffic Incident Decision Support](https://github.com/hoanghuyho2k/traffic-incident-decision-support) *(case study)* | Operator-in-the-loop platform combining traffic simulation, multi-objective optimisation and LLM decision support | Backend / Integration Lead: runtime status and debug APIs, pause/resume control, cross-component debugging | Python, Flask, NSGA-II, SUMO |
| 🩺 [SACA: Adaptive Clinical Assistant](https://github.com/hoanghuyho2k/SACA) · **[live demo](https://saca-assessment-demo.onrender.com)** | Multilingual (English and Kriol) symptom triage app for remote communities | Backend Developer: FastAPI assessment API and hybrid ML/rule engine. After the course I fixed a Kriol emergency under-triage bug and added validation, 41 tests and CI | Python, FastAPI, scikit-learn, Flutter |
| 🛡️ [Sentinel](https://github.com/hoanghuyho2k/sentinel) | Release governance dashboard that scores commit risk and recommends release freezes | Full-stack contributor | FastAPI, React, Docker |

## 🛠️ Tech

**Languages:** Java · TypeScript · JavaScript · Python · SQL<br>
**Backend:** Spring Boot · Spring Security · NestJS · Node.js · FastAPI · Flask<br>
**Data:** PostgreSQL · Redis · BullMQ · JPA/Hibernate · Flyway · MySQL<br>
**Cloud & DevOps:** Docker · GitHub Actions · AWS (EC2, S3, CloudWatch) · Render · Linux<br>
**Testing:** JUnit 5 · MockMvc · Testcontainers · automated integration testing
