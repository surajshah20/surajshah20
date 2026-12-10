<p align="center">
  <img src="assets/hero.svg" alt="Suraj Kumar Sah — Full-Stack Software Engineer" width="100%"/>
</p>

<p align="center">
  <a href="mailto:suraj27227@gmail.com"><img src="https://img.shields.io/badge/Email-suraj27227%40gmail.com-ff7a45?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/surajshahcs"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://portfolio-ebon-six-74.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-View_site-2b3340?style=for-the-badge&logo=vercel&logoColor=white"/></a>
  <a href="https://github.com/surajshah20"><img src="https://img.shields.io/badge/GitHub-surajshah20-2b3340?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

<p align="center">
  <img src="assets/metrics.svg" width="100%"/>
</p>

<br/>

**BSc (Hons) Computer Systems Engineering** graduate from **ISMT College** (affiliated with the **University of Sunderland, UK**), available for full-time junior software engineering roles.

I architect and ship production React, Node.js and PostgreSQL platforms. I'm the creator of **BlushBook** (a commercial web-to-print SaaS with 30+ physical print orders fulfilled across Nepal), **Agency OS** (a multi-tenant B2B SaaS platform for digital marketing agencies), **Aasan** (an immersive 3D stadium & cinema ticketing platform with 15,000+ instanced seats rendered at 60 FPS in Three.js/WebGL), **DevGuard AI** (an autonomous AST + LLM security code-review agent) and **TenderMero** (a procurement intelligence and tender aggregation platform).

My foundations: complex client-side canvas state (Konva.js / Zustand), high-DPI client-side print pipelines (jsPDF at 300 DPI), real-time 3D WebGL graphics and performance optimization (Three.js / React Three Fiber), deterministic static analysis (ESLint API / AST), asynchronous AI ingestion pipelines, and relational database indexing (PostgreSQL tsvector / GIN).

<br/>

<img src="assets/t-work.svg" width="100%"/>

<br/>

<p align="center">
  <a href="https://getblushbook.com"><img src="assets/b-blushbook.svg" width="100%" alt="BlushBook"/></a>
</p>
<!-- Uncomment once assets/b-agencyos.svg is created:
<p align="center">
  <a href="https://campaign-management-system-silk.vercel.app/"><img src="assets/b-agencyos.svg" width="100%" alt="Agency OS"/></a>
</p>
-->
<p align="center">
  <a href="https://aasan.vercel.app/"><img src="assets/b-aasan.svg" width="100%" alt="Aasan 3D Ticketing"/></a>
</p>
<p align="center">
  <a href="https://devguardai-gqng.onrender.com"><img src="assets/b-devguard.svg" width="100%" alt="DevGuard AI"/></a>
</p>
<p align="center">
  <a href="https://tender-mero.vercel.app/"><img src="assets/b-tendermero.svg" width="100%" alt="TenderMero"/></a>
</p>

<p align="center">
  <a href="https://explorehimalaya.vercel.app"><img src="assets/c-explorehimalaya.svg" width="49%" alt="ExploreHimalaya"/></a>
  <a href="https://github.com/surajshah20/primetrade-backend"><img src="assets/c-primetrade.svg" width="49%" alt="PrimeTrade"/></a>
  <a href="https://github.com/surajshah20/ai-solutions"><img src="assets/c-aisolutions.svg" width="49%" alt="AI-Solutions"/></a>
  <a href="https://finance-dashboardui.netlify.app/"><img src="assets/c-ledger.svg" width="49%" alt="Ledger"/></a>
</p>

<p align="center"><sub>Click any project to open it · Expand below for full case studies</sub></p>

<details open>
<summary><b>📚 BlushBook — Commercial Web-to-Print Photobook SaaS</b></summary>

A live production web-to-print platform enabling customers across Nepal to design, customize, and order physical photobooks, fulfilling **30+ custom print orders**.

- **Canvas Architecture:** interactive HTML5 Konva.js canvas engine with real-time element transformations, photo pan/zoom cropping geometry, and dynamic snap-alignment guides.
- **300 DPI Print Pipeline:** in-browser PDF compilation with **jsPDF** producing 300 DPI production-ready PDFs with automated bleed margins and dynamic spine-width calculations.
- **State & Draft Recovery:** **Zustand** state management with multi-step undo/redo history snapshots and automated draft recovery to prevent data loss in long design sessions.
- **Cold-Start Elimination:** template loading cut from **~15s to near-instant** by resolving PostgreSQL cold starts through in-memory route caching and pre-bundled static snapshots.
- **Backend & RBAC:** REST APIs with role-based access control (Admin/User), PostgreSQL data management, and Cloudinary media pipelines.

**Stack:** React · Node.js · Express · PostgreSQL · Konva.js · Zustand · Cloudinary · jsPDF  
👉 [getblushbook.com](https://getblushbook.com)

</details>

<details>
<summary><b>🏢 Agency OS — Multi-Tenant SaaS Platform for Digital Marketing Agencies</b></summary>

A full-stack, multi-tenant B2B SaaS platform unifying client CRM, campaign orchestration, content approvals, ad spend analytics, and team operations into a single workspace.

- **Multi-Tenant Isolation & Workspace Switching:** backend-enforced tenant boundaries (`x-agency-id` scoping across all Prisma queries) allowing users to belong to and switch between multiple isolated agency workspaces without re-authenticating.
- **Granular RBAC (7 Personas):** policy-based access control enforced in Express middleware across *Agency Owner*, *Admin*, *Campaign Manager*, *Designer*, *Content Writer*, *Marketing Executive*, and restricted *External Client* roles.
- **Campaigns & 5-Column Kanban:** multi-platform campaign lifecycle (`DRAFT` → `ACTIVE` → `COMPLETED`) paired with an interactive Kanban task board, detail side panels, and threaded team comments.
- **Content Studio & Client Approval Portal:** immutable creative version history (`V1` → `V2`) and an isolated external portal where brand clients preview assets and click *Approve* or *Request Changes*.
- **SaaS Billing, Quotas & Production Stack:** subscription tier enforcement (*Starter / Growth / Enterprise*), multi-currency support (NPR, USD, EUR, GBP, INR), hybrid JWT + `httpOnly` cookie auth, and responsive mobile drawer navigation.

**Stack:** React 18 · TypeScript · Vite · Tailwind CSS · TanStack Query · Node.js · Express · PostgreSQL (Neon) · Prisma ORM · Zod  
👉 [Live Demo](https://campaign-management-system-silk.vercel.app/) · [GitHub](https://github.com/surajshah20/campaign-management-system)

</details>

<details>
<summary><b>🏟️ Aasan (आसन) — Interactive 3D Stadium & Cinema Ticketing Platform</b></summary>

An immersive 3D venue visualization and seat-reservation platform for Nepal (TU Cricket Ground & QFX Cinemas) featuring true eye-level perspective previews before booking.

- **3D Spatial Sightlines:** interactive 3D digital twins of TU Cricket Ground (15,000+ instanced seats) and cinema auditoriums with smooth lerped camera swoops to exact seat eye-coordinates.
- **High-Performance WebGL Engine:** cut draw calls by **80% (904 to 175)** via geometry batching, seat LODs, raycast gating, and an adaptive DPR regulator sustaining **60 FPS** on throttled mobile.
- **Demand Render Loop & Zero Leaks:** invalidation-driven frameloop and verified zero Three.js memory leaks across 10 consecutive venue switches through complete buffer/texture disposal.
- **Local Ticketing & Offline Passes:** 5-minute hold timer, simulated Nepali wallets (**eSewa**, **Khalti**, **Fonepay**, **IME Pay**), and client-side vector A4 PDF / PNG pass generator with embedded Devanagari typography.
- **Universal Accessibility:** short URL deep-linking (`/stadium/:venue/:stand/:block/:seat`), bilingual i18n (English/नेपाली), and an automated 2D SVG accessible fallback for low-end hardware.

**Stack:** React 18 · TypeScript · Three.js · React Three Fiber · Zustand · Tailwind CSS · jsPDF  
👉 [Live Demo](https://aasan.vercel.app/) · [GitHub](https://github.com/surajshah20/aasan)

</details>

<details>
<summary><b>🛡️ DevGuard AI — Autonomous Code Review & Security Analysis Agent</b></summary>

A full-stack security review agent combining deterministic AST static analysis with Google Gemini LLMs to detect vulnerabilities, explain root causes, and propose automated git patch fixes.

- **Hybrid Analysis Engine:** deterministic AST static analysis + Google Gemini LLMs to uncover vulnerabilities, evaluate root causes, and suggest actionable remediation.
- **In-Memory GitHub Inspection:** repository scanner over the GitHub REST API bounding file size/counts, redacting credentials (PATs, AWS keys, secret tokens), and mitigating prompt injection through strict isolation.
- **OWASP & Static Rules:** custom detector covering OWASP Top 10 and CWEs (command injection, SQLi, eval, path traversal, weak crypto) plus an in-memory ESLint engine with zero disk writes.
- **Automated Patch Delivery:** generates unified git diff patches (`.patch`) applied instantly via `git apply`.
- **CI & Automated Tests:** dark-theme dashboard with severity distribution bars, filtering and markdown reports, backed by **44 automated tests** and a GitHub Actions CI workflow.

**Stack:** Node.js · Express · React · Vite · Google Gemini API · ESLint API · Zod · Octokit  
👉 [Live Demo](https://devguardai-gqng.onrender.com)

</details>

<details>
<summary><b>🏛️ TenderMero — Centralized Procurement & Tender Intelligence Platform</b></summary>

An institutional-grade tender aggregation platform for Nepal, collecting, standardizing, and indexing public procurement notices from PPMO and e-GP portals into a searchable full-stack marketplace.

- **AI Ingestion Pipeline:** asynchronous crawler using Firecrawl and Claude AI schema extraction, transforming heterogeneous public notices into typed JSON records with automated deadline tracking.
- **PostgreSQL GIN Full-Text Search:** database-level search via `tsvector` and GIN indexing with automated triggers, plus SHA-256 cryptographic deduplication and exponential backoff retry safeguards.
- **Transactional Integrity:** relational PostgreSQL schema on Neon with `node-pg-migrate` migrations and ACID transaction rollbacks for multi-record ingestion.
- **Server-State Caching:** React 18 dashboard with **TanStack Query v5** for intelligent caching, background revalidation, instant sector filtering, and personal watchlist tracking.
- **Production Security:** hybrid authentication (JWT + rotating `httpOnly` refresh cookies with cross-site `SameSite=None`), rate limiting, and role-based access control (Admin/Bidder).

**Stack:** React 18 · Node.js · Express · PostgreSQL · TanStack Query · Firecrawl · Claude AI · Neon · Vite  
👉 [Live Demo](https://tender-mero.vercel.app/) · [GitHub](https://github.com/surajshah20/TenderMero)

</details>

<details>
<summary><b>🏔️ ExploreHimalaya — Trekking Booking Platform</b></summary>

End-to-end trekking booking application with destination pages, interactive booking workflows, and payment integration for multi-tier packages.

- **Booking Workflows:** destination browsing, itinerary selection, and multi-tier package reservation workflows.
- **REST Architecture:** RESTful endpoints handling package details, user inquiries, and booking transactions backed by PostgreSQL.

**Stack:** React · Node.js · Express · PostgreSQL · REST APIs  
👉 [Live Demo](https://explorehimalaya.vercel.app) · [GitHub](https://github.com/surajshah20/explorehimalaya)

</details>

<details>
<summary><b>💹 PrimeTrade — Full-Stack Trading Platform</b></summary>

Trading platform backend and React dashboard with JWT authentication, role-based access control, and protected PostgreSQL-backed routes.

- **Authentication & RBAC:** secure token signing, bcrypt password encryption, and middleware guards safeguarding trader and admin operations.
- **Transactional Reliability:** protected RESTful endpoints backed by PostgreSQL with transactional integrity.

**Stack:** React · Node.js · Express · PostgreSQL · JWT  
👉 [GitHub](https://github.com/surajshah20/primetrade-backend)

</details>

<details>
<summary><b>🤖 AI-Solutions — AI Startup Platform & CMS (Capstone)</b></summary>

Full-stack academic capstone project featuring a custom content management system, bcrypt-secured admin dashboard, and an integrated AI assistant.

- **Admin CMS:** secure CMS with full CRUD capabilities, bcrypt password encryption, and session authentication.
- **Rigorous Verification:** validated reliability and edge-case resilience through **58 documented black-box test cases**.

**Stack:** Node.js · Express · PostgreSQL · EJS · bcrypt  
👉 [GitHub](https://github.com/surajshah20/ai-solutions)

</details>

<details>
<summary><b>💰 Ledger — Finance & Expense Analytics Dashboard</b></summary>

A responsive personal finance dashboard featuring balance analytics, transaction CRUD, simulated role-based access, and light/dark themes.

- **Reactive State Engine:** lightweight reactive state store in vanilla JS with localStorage, keeping UI and data in sync without a third-party framework.
- **Data Visualization:** Chart.js to visualize cash-flow dynamics, spending distribution, and real-time balance trends.

**Stack:** Vanilla JavaScript (ES6+) · HTML5 · CSS3 · Chart.js  
👉 [Live Demo](https://finance-dashboardui.netlify.app/) · [GitHub](https://github.com/surajshah20/finance-dashboard)

</details>

<br/>

<img src="assets/t-skills.svg" width="100%"/>

<br/>

<p align="center"><img src="assets/skills.svg" width="100%"/></p>

<br/>

<img src="assets/t-stack.svg" width="100%"/>

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,react,vite,html,css,tailwind,threejs,nodejs,express,nextjs,postgresql,prisma,mongodb,vercel,githubactions,git,github,postman,figma&perline=10" />
</p>

<br/>

<img src="assets/t-road.svg" width="100%"/>

<br/>

<p align="center"><img src="assets/roadmap.svg" width="100%"/></p>

<br/>

<img src="assets/t-stats.svg" width="100%"/>

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=surajshah20&show_icons=true&theme=dark&hide_border=true&bg_color=00000000&title_color=ff7a45&icon_color=ff7a45"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=surajshah20&layout=compact&theme=dark&hide_border=true&bg_color=00000000&title_color=ff7a45"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=surajshah20&theme=dark&hide_border=true&background=00000000&ring=ff7a45&fire=ff7a45&currStreakLabel=ff7a45"/>
</p>

<br/>

<p align="center"><a href="mailto:suraj27227@gmail.com"><img src="assets/contact.svg" width="100%" alt="Looking for a developer? Let's talk."/></a></p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=surajshah20&style=flat-square&color=ff7a45&label=PROFILE+VIEWS" alt="views"/>
</p>
