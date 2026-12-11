# Hi, I'm Patryk 👋

Full-stack developer working across **C#/.NET** and **TypeScript**: production REST APIs and ERP integrations, React/SvelteKit frontends and cross-platform desktop apps.
Open to backend and full-stack opportunities.

## 🧭 What I do

**ERP integrations.** My professional niche is Comarch ERP Optima: REST APIs over its COM interface, data importers (CSV/XML/Excel/DBF) and scriptable ETL workflows connecting the ERP with e-commerce, B2B and WMS platforms.

**Backend engineering.** ASP.NET Core and NestJS in production: GraphQL APIs, OIDC/auth flows, background job services (Quartz.NET), integration tests against real databases with Testcontainers.

**Frontend and desktop.** React, SvelteKit and Avalonia UI (ReactiveUI/MVVM), including a reusable SvelteKit component library with theming and built-in i18n.

**Security-minded by default.** Encrypted PII at rest (AES-256-GCM), refresh-token rotation, RBAC with server-side ownership checks, rate limiting, CSP. I also built [Cyber Radar](https://github.com/pikoseq9/Cyber-Radar) to track vulnerabilities in the tools I actually use.

**Agentic AI workflows.** I use Claude Code daily and build my own tooling around it, from a multi-agent investment research team ([Invest Agent](https://github.com/pikoseq9/Invest-Agent)) to [claude-session-planner](https://github.com/pikoseq9/claude-session-planner) and [Cyber Radar](https://github.com/pikoseq9/Cyber-Radar). My rule: code does the numbers and filtering, the model only reads and judges.

## 🛠️ Selected work

| Project | What it is | Stack |
|---|---|---|
| **Social Services Appointment System** | Commercial booking and scheduling platform for Social Services Centers, built solo end-to-end: architecture, GDPR-grade data protection and Dockerized production deployment. *(closed source, happy to walk through the architecture)* | NestJS · React · Prisma · PostgreSQL · Docker · Traefik |
| **[Cyber Radar](https://github.com/pikoseq9/Cyber-Radar)** | Self-hosted security news filter: pick the tools you use and get only the relevant CVEs, CISA KEV entries and advisories on Discord. Urgent alerts arrive instantly, the rest in a daily digest. LLM triage runs sandboxed with no tool access. *(Polish UI)* | SvelteKit · Node.js · SQLite · Claude Code · discord.js |
| **[Invest Agent](https://github.com/pikoseq9/Invest-Agent)** | Self-hosted investment research assistant: a deterministic data pipeline scores stocks and ETFs (technical, fundamental and valuation metrics), then a team of Claude agents (macro, fundamentals, bull/bear debate, risk manager, CIO) writes weekly and monthly reports. Personal finances live in a separate YubiKey-protected vault the agents can never read, and that isolation is enforced by tests. *(Polish UI)* | SvelteKit · TypeScript · Node.js · SQLite · Claude Code · WebAuthn · discord.js |
| **[claude-session-planner](https://github.com/pikoseq9/claude-session-planner)** | Budget-aware task planner for Claude Code: scans a repo for pending work and prints a prioritized task queue sized to your budget. | TypeScript · Node.js |
| **Budget Spy** | SaaS-style household budget tracker: multi-workspace isolation, TOTP 2FA, envelope budgeting, offline PWA. *(private)* | Next.js · Prisma · PostgreSQL |

## 🧰 Toolbox

**Backend:** C# · ASP.NET Core · NestJS · Node.js · GraphQL · Quartz.NET
**Frontend & desktop:** TypeScript · React · Next.js · SvelteKit · Avalonia UI
**Data:** PostgreSQL · SQL Server · Prisma · EF Core
**DevOps & testing:** Docker · Traefik · GitHub Actions · Testcontainers

## 🔭 Currently

- CS student at Silesian University of Technology
- Deepening distributed systems and auth: implementing an OIDC server in my backend platform
- Reach me on [LinkedIn](https://www.linkedin.com/in/patryk-weklicz-300925363) or at `weklicz.patryk [at] gmail.com`
