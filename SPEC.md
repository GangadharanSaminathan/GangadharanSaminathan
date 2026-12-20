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

## 4. Content decisions
- **Headline**: "Full-Stack Engineer · Observability & Grafana Plugins · Node.js · Flutter". Based on the repo evidence; the user can edit it.
- **Featured projects**: public repos only, so every link opens for visitors. Forks are excluded.
- **Private work**: mentioned in a general way in "What I do" (mobile + AI app). Not named or linked.
- **Tech stack**: only technologies that appear in code or manifests.
- **Contact badges**: GitHub only for now. LinkedIn, website and email are not on the profile, so they are left as commented-out placeholders and none are made up.
- **No invented claims**: no years of experience, employer or metrics that the repos don't show.

## 5. Deliverables
- `README.md` — the profile page
- `SPEC.md` — this document
- A new public repo `GangadharanSaminathan/GangadharanSaminathan` on branch `main`

## 6. Acceptance
- The repo exists and is public, and its README renders on the profile page
- All project links resolve (public repos)
- Every skill icon and badge renders

## 7. Follow-ups for the owner
- Fill in the LinkedIn, website and email placeholders in `README.md`
- Set bio and location under GitHub → Settings → Profile
- Add descriptions and topics to the public repos (most are blank; Fiservproject says "testinig")
