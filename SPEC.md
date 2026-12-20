# Spec: GitHub Profile README — `GangadharanSaminathan/GangadharanSaminathan`

## 1. Goal
Create the special GitHub profile repository (repo name == username) whose `README.md`
renders at the top of https://github.com/GangadharanSaminathan.

## 2. Reference
Layout modelled on https://github.com/DineshKuppan/DineshKuppan :
1. Centered header — role headline, one-line pitch, contact badges (shields.io)
2. 🔭 What I do — 2×2 table of focus areas
3. 🛠️ Featured projects — table: project · highlights · stack badges
4. 🧰 Tech stack — skillicons.dev strip
5. 🌱 Currently exploring
6. 💬 Ask me about
7. ⚡ Fun fact (collapsible `<details>`)
8. GitHub stats card

Only the structure is reused. All content comes from this account's own repositories.

## 3. Source data (audit of repos, 2026-12-20)

| Repo | Visibility | Evidence (from manifests) |
|---|---|---|
| service-graph-scenes-plugin | public | TypeScript, React, @grafana/scenes, D3, Webpack, Jest, GitHub Actions CI |
| grafana-scenes-custom-plugins | public | Grafana Scenes app plugin: TS/React, @grafana/scenes-ml, RxJS, Go backend (grafana-plugin-sdk-go), Docker Compose, Playwright e2e, Jest |
| Fiservproject (express-typescript-app) | public | Express, TypeScript, Pino, Helmet, CORS, Jest + Supertest |
| next-product-site | public (fork) | Next.js, Tailwind, Storybook, Jest, Docker, GitHub Actions |
| Task (ThreadTask) | public | Java 17, Spring Boot, Maven |
| Padayatra | **private** | React 19, Vite, Tailwind, Express, Google Gemini (`@google/genai`), Flutter/Dart app, Android release CI |
| padayatra-backend | **private** | Node.js, Express, JWT, MySQL / SQLite, Swagger |
| digital-yatra | **private** | Flutter + Node (README only) |

### 3a. Resume (provided 2026-12-20)
Current designation: Senior Site Reliability Engineer at Cognizant (updated by the owner 2026-12-20; the resume says Senior Software Engineer B2). Location: Bangalore, Karnataka, India (updated by the owner 2026-12-20; the resume says Chennai). 14+ years of experience. Areas: Node.js/TypeScript/React, AWS serverless and microservices,
observability (Grafana Enterprise, Scenes, Prometheus/Mimir, Loki, OpenTelemetry), applied AI (LangGraph, LangChain,
Azure OpenAI, MCP, Portkey). Earlier role: Team Lead at InfoWave Knowledgeware (2011–2019). Education: BCA (Alagappa University) and a Diploma in IT (NTTF).

## 4. Content decisions
- **Headline**: "Senior Site Reliability Engineer · Observability & AIOps · Full-Stack · Applied AI". The current designation comes first, and observability is moved forward to match the SRE role.
- **Experience**: employers and client names (Albertsons, Toyota, Victory Capital, Smarthinking, Show On The Cloud) are shown, as the owner asked on 2026-12-20.
- **Achievements**: the resume metrics are kept, with their client names.
- **Excluded personal data**: the phone number is left off the public page. Email and location are shown.
- **Featured projects**: public repos only, so every link opens for visitors. Forks are excluded.
- **Private work**: mentioned in a general way in "What I do" (mobile + AI app). Not named or linked.
- **Tech stack**: what appears in the repos, plus the resume skills. Skills without a skill icon get a shields.io badge.
- **Contact badges**: GitHub and Email (from the resume). LinkedIn (https://www.linkedin.com/in/gangadharan-saminathan/).
- **No invented claims**: every claim comes from the repos or the resume.

## 5. Deliverables
- `README.md` — the profile page
- `SPEC.md` — this document
- A new public repo `GangadharanSaminathan/GangadharanSaminathan` on branch `main`

## 6. Acceptance
- The repo exists and is public, and its README renders on the profile page
- All project links resolve (public repos)
- Every skill icon and badge renders

## 7. Follow-ups for the owner
- Set bio and location under GitHub → Settings → Profile
