<p align="center">
  <img src="assets/hero.svg" alt="Suraj Kumar Sah, full-stack developer in Kathmandu" width="100%"/>
</p>

<p align="center">
  <a href="mailto:suraj27227@gmail.com"><img src="https://img.shields.io/badge/Email-suraj27227%40gmail.com-ff7a45?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/surajshahcs"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://surajkumars.com.np/"><img src="https://img.shields.io/badge/Portfolio-View_site-2b3340?style=for-the-badge&logo=vercel&logoColor=white"/></a>
  <a href="https://github.com/surajshah20"><img src="https://img.shields.io/badge/GitHub-surajshah20-2b3340?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

<p align="center">
  <img src="assets/metrics.svg" width="100%" alt="55+ print orders, 17,592-seat 3D ground, 40 homes to explore, 44 automated tests"/>
</p>

<br/>

Hi, I'm Suraj. I'm a full-stack developer in Kathmandu with a BSc (Hons) in Computer Systems Engineering from ISMT College (University of Sunderland). My results are out and the certificate is waiting on convocation.

I mostly build with **React, Node.js and PostgreSQL**, and I like projects that end with something real. A customer gets a printed photobook. A cinema seat can be tried before it is booked. A security scanner hands you a patch you can `git apply`.

The one I'm proudest of is **[BlushBook](https://getblushbook.com)**, a web-to-print photobook shop I founded in January 2026. People across Nepal design a book in the browser and order it, and it has made **NPR 1,03,188 in sales with 55+ books delivered** so far. Running something live with real customers taught me more about auth, order flows and "why is this slow" than any coursework did.

I also co-run **[RASH Studio](https://rashstudio.in)**, a two-person design and development studio, with my brother Sagar. He designs, I build.

I'm looking for a **full-time junior developer role or an onsite internship in Kathmandu**. The fastest way to reach me is [email](mailto:suraj27227@gmail.com).

<br/>

<img src="assets/t-work.svg" width="100%"/>

<br/>

<p align="center">
  <a href="https://getblushbook.com"><img src="assets/b-blushbook.svg" width="100%" alt="BlushBook"/></a>
</p>
<p align="center">
  <a href="https://basta-pi.vercel.app/"><img src="assets/b-basta.svg" width="100%" alt="Basta, an interactive school shop concept"/></a>
</p>
<p align="center">
  <a href="https://ukalo-pi.vercel.app/"><img src="assets/b-ukalo.svg" width="100%" alt="Ukalo, a trek booking concept with a live WebGL map"/></a>
</p>
<p align="center">
  <a href="https://manzil-beryl.vercel.app/"><img src="assets/b-manzil.svg" width="100%" alt="Manzil, a lunch carrier concept"/></a>
</p>
<p align="center">
  <a href="https://aangan-two-iota.vercel.app/"><img src="assets/b-aangan.svg" width="100%" alt="Aangan, a courtyard tower concept"/></a>
</p>
<p align="center">
  <a href="https://campaign-management-system-silk.vercel.app/"><img src="assets/b-agencyos.svg" width="100%" alt="Agency OS"/></a>
</p>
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
  <a href="https://rashstudio.in"><img src="assets/b-rash.svg" width="100%" alt="RASH Studio, a two-person design and development studio"/></a>
</p>

<p align="center">
  <a href="https://explorehimalaya.vercel.app"><img src="assets/c-explorehimalaya.svg" width="49%" alt="ExploreHimalaya"/></a>
  <a href="https://github.com/surajshah20/primetrade-backend"><img src="assets/c-primetrade.svg" width="49%" alt="PrimeTrade"/></a>
  <a href="https://github.com/surajshah20/ai-solutions"><img src="assets/c-aisolutions.svg" width="49%" alt="AI-Solutions"/></a>
  <a href="https://finance-dashboardui.netlify.app/"><img src="assets/c-ledger.svg" width="49%" alt="Ledger"/></a>
</p>

<p align="center"><sub>Click a card to open the project. The longer write-ups are below.</sub></p>

<details open>
<summary><b>BlushBook</b> · web-to-print photobook SaaS · Jan 2026 to now</summary>

<br/>

A photobook editor that runs in the browser, with a real shop behind it. You design the book, place the order, and it gets printed and delivered. 55+ orders so far, all across Nepal.

- **The editor** is a Konva.js canvas: drag and transform elements, pan and zoom photos inside their frames, and snap to alignment guides.
- **Print prep happens in the browser.** jsPDF builds a 300 DPI PDF with bleed margins and a calculated spine width, so the file that comes out is ready for the printer.
- **Nothing gets lost.** Zustand keeps undo/redo snapshots and recovers drafts, which matters in a long design session.
- **The 15-second problem.** Templates took ~15s to load because of PostgreSQL cold starts. In-memory route caching plus pre-bundled static snapshots made it near-instant.
- **Behind it:** REST APIs with Admin/User roles, PostgreSQL, Cloudinary for images. I also tested the auth, editor and order flows by hand (functional and regression).

**Stack:** React · Node.js · Express · PostgreSQL · Konva.js · Zustand · Cloudinary · jsPDF
[getblushbook.com](https://getblushbook.com)

</details>

<details>
<summary><b>Basta</b> · interactive school shop concept · Dec 2026</summary>

<br/>

A school shop told as one evening. You name the bag, sharpen a pencil, fill the tin and cover the books, then hang it up for the morning. It's a concept, so nothing is sold or charged.

- **The basket is the product.** No cart page. You drag or tap things into a pencil tin and the total updates as they land. Class 1, 6 and 10 each get their own shelf, books and prices.
- **3D objects, no 3D engine.** The objects were modelled and rendered in Blender, then delivered as images. The pencil turns through 24 frames on a canvas, and all the JavaScript is 36 KB gzipped.
- **Playable without a mouse.** The tin, the books and the hold-to-pack button all work from the keyboard, and reduced motion is respected.
- **Tested from first scene to last.** Playwright plays through the shop at four screen sizes looking for overlaps, cut-off text and small buttons, and axe-core checks each scene up to packing.

**Stack:** JavaScript · GSAP · Canvas · Vite · Blender · Playwright · axe-core
[Live demo](https://basta-pi.vercel.app/) · [GitHub](https://github.com/surajshah20/basta)

</details>

<details>
<summary><b>Ukalo (उकालो)</b> · trek booking concept in WebGL · 2026</summary>

<br/>

Trek sites sell the photograph, but how high you sleep decides how many days you need. Ukalo makes height the first question: pick an altitude and see which of four treks in Nepal reach it. It's a RASH Studio concept, so nothing is booked or charged. Design by Sagar Shah, build by me.

- **A real map, drawn live.** The terrain is measured elevation data. WebGL2 draws the contours, shading and colour in real time.
- **Paced by a rule.** Above 3,000 m, no night is more than 500 m higher than the last. The test run fails if an itinerary breaks that.
- **No libraries on the page.** No UI, map or animation library. All the JavaScript is about 20 KB gzipped.
- **Tested end to end.** Playwright checks the ruler, filters, booking form and layouts, including keyboard use.

**Stack:** JavaScript · WebGL2 · GLSL · Vite · Python · Playwright · axe-core
[Live demo](https://ukalo-pi.vercel.app/) · [GitHub](https://github.com/surajshah20/ukalo)

</details>

<details>
<summary><b>Agency OS</b> · multi-tenant SaaS for marketing agencies</summary>

<br/>

One workspace for client CRM, campaigns, content approvals, ad spend analytics and team tasks. Built so one account can belong to several agencies without ever seeing across the wall between them.

- **Tenant isolation.** Every Prisma query is scoped by `x-agency-id` on the backend, and users can switch between agency workspaces without logging in again.
- **Seven roles:** Agency Owner, Admin, Campaign Manager, Designer, Content Writer, Marketing Executive and a restricted External Client. Access rules live in Express middleware, not just in the UI.
- **Campaigns and a 5-column Kanban** (`DRAFT` → `ACTIVE` → `COMPLETED`), with side panels and threaded comments.
- **Content Studio and approval portal.** Creatives keep an immutable version history (V1, V2...), and the client previews them in an isolated portal and clicks *Approve* or *Request Changes*.
- **SaaS plumbing:** Starter / Growth / Enterprise quotas, five currencies (NPR, USD, EUR, GBP, INR), JWT plus `httpOnly` cookie auth, and a mobile drawer nav.

**Stack:** React 18 · TypeScript · Vite · Tailwind CSS · TanStack Query · Node.js · Express · PostgreSQL (Neon) · Prisma · Zod
[Live demo](https://campaign-management-system-silk.vercel.app/) · [GitHub](https://github.com/surajshah20/campaign-management-system)

</details>

<details>
<summary><b>Aasan (आसन)</b> · cinema and cricket seat booking concept</summary>

<br/>

Sit in the seat before you buy it. A RASH Studio concept: the films, hall and match are made up, and no money is taken.

- **A view from your seat.** A 418-seat cinema hall and a 17,592-seat cricket ground, lit in Blender.
- **No double booking.** A seat is held for ten minutes, and the database refuses a second hold on it.
- **Payments checked on the server.** An order counts only when eSewa or Khalti confirms it. Tested against stand-ins, not real merchant accounts.
- **Tickets.** A signed code that opens the door once.

**Stack:** JavaScript · Three.js · Vite · Node.js · SQLite / PostgreSQL · Blender
[Live demo](https://aasan.vercel.app/) · [GitHub](https://github.com/surajshah20/aasan)

</details>

<details>
<summary><b>Manzil (मंज़िल)</b> · lunch carrier concept · 2026</summary>

<br/>

An invented product, designed as a small building: each tier is a storey. A RASH Studio concept, not for sale.

- **Modelled first.** The carrier is a 3D model with real dimensions, and every picture is rendered from it.
- **Scroll to unstack, then build your own** from two to five storeys.

**Stack:** React · GSAP · Motion · Vite · Blender
[Live demo](https://manzil-beryl.vercel.app/) · [GitHub](https://github.com/surajshah20/manzil)

</details>

<details>
<summary><b>Aangan (आँगन)</b> · courtyard tower concept · 2026</summary>

<br/>

Forty homes to buy or rent above Phewa Lake, each with its own courtyard and tree. A RASH Studio concept: the building and prices are invented.

- **Turn the tower** through day, dusk and night, then fly to any floor.
- **Walk the show home**, with eight places to look all round.
- **Real ground.** The hills and lake are shaped from open elevation data.

**Stack:** JavaScript · WebGL · Vite · Blender
[Live demo](https://aangan-two-iota.vercel.app/) · [GitHub](https://github.com/surajshah20/aangan)

</details>

<details>
<summary><b>DevGuard AI</b> · security code review agent</summary>

<br/>

Point it at a GitHub repo. Static analysis finds the problems, Google Gemini explains the root cause, and you get a unified `.patch` you can apply with `git apply`.

- **Two engines, on purpose.** Deterministic AST rules (OWASP Top 10 and CWEs: command injection, SQLi, `eval`, path traversal, weak crypto) plus an in-memory ESLint engine, with the LLM layered on top for explanation and fixes.
- **Careful with other people's code.** It reads repos over the GitHub REST API, caps file sizes and counts, redacts credentials (PATs, AWS keys, tokens), and isolates scanned content to blunt prompt injection. Nothing is written to disk.
- **Usable output:** a dark dashboard with severity bars and filtering, plus markdown reports.
- **Tested:** 44 automated tests and a GitHub Actions CI workflow.

**Stack:** Node.js · Express · React · Vite · Google Gemini API · ESLint API · Zod · Octokit
[Live demo](https://devguardai-gqng.onrender.com) · [GitHub](https://github.com/surajshah20/devguardai)

</details>

<details>
<summary><b>TenderMero</b> · procurement and tender aggregator for Nepal</summary>

<br/>

Public procurement notices from the PPMO and e-GP portals, collected into one searchable place instead of scattered across sites.

- **Ingestion pipeline.** An async crawler (Firecrawl) feeds Claude, which extracts typed JSON from messy notices, with deadline tracking on top.
- **Search in the database.** PostgreSQL `tsvector` with a GIN index and triggers, SHA-256 deduplication, and exponential-backoff retries.
- **Safe writes.** Neon Postgres, `node-pg-migrate` migrations, and transactions that roll back cleanly when a multi-record ingest fails.
- **Fast UI.** React 18 with TanStack Query v5 for caching and background revalidation, sector filters and a personal watchlist.
- **Auth:** JWT plus rotating `httpOnly` refresh cookies (cross-site `SameSite=None`), rate limiting, Admin and Bidder roles.

**Stack:** React 18 · Node.js · Express · PostgreSQL · TanStack Query · Firecrawl · Claude API · Neon · Vite
[Live demo](https://tender-mero.vercel.app/) · [GitHub](https://github.com/surajshah20/TenderMero)

</details>

<details>
<summary><b>RASH Studio</b> · design and development studio · 2026 to now</summary>

<br/>

A two-person studio I run with my brother Sagar Shah. He designs, I build, and we take an idea from first sketch to a live site.

- **[Ukalo](https://ukalo-pi.vercel.app/):** a trek booking concept with a live WebGL map of real elevation data.
- **[Jal](https://rashstudio.in/concepts/jal/):** a paper mill concept site in hand-written WebGL.
- **[Manzil](https://manzil-beryl.vercel.app/):** a lunch carrier concept driven by a 3D model with real dimensions.
- **[Aangan](https://aangan-two-iota.vercel.app/):** a courtyard tower above Phewa Lake that you can walk into.
- **[Aasan](https://aasan.vercel.app/):** cinema and cricket seats you can sit in before you buy.

**Stack:** WebGL · GLSL · JavaScript · React · GSAP
[rashstudio.in](https://rashstudio.in)

</details>

<details>
<summary><b>ExploreHimalaya</b> · trekking booking platform · Mar 2026</summary>

<br/>

Browse Nepal treks, plan with the built-in AI guide, pick an itinerary and book a multi-tier trekking package, with payment integration. REST endpoints for packages, inquiries and bookings, backed by PostgreSQL.

**Stack:** React · Node.js · Express · PostgreSQL
[Live demo](https://explorehimalaya.vercel.app) · [GitHub](https://github.com/surajshah20/explorehimalaya)

</details>

<details>
<summary><b>PrimeTrade</b> · trading platform backend and dashboard</summary>

<br/>

A trading backend with a React dashboard. Tokens are signed with JWT, passwords hashed with bcrypt, and middleware guards separate trader and admin actions on PostgreSQL-backed routes with transactional integrity.

**Stack:** React · Node.js · Express · PostgreSQL · JWT
[GitHub](https://github.com/surajshah20/primetrade-backend)

</details>

<details>
<summary><b>AI-Solutions</b> · capstone CMS · Feb 2026</summary>

<br/>

My capstone: a custom CMS for a fictional AI startup, with a bcrypt-secured admin dashboard, session auth, full CRUD and an AI assistant. I wrote **58 black-box test cases** for it, which is where I got into testing properly.

**Stack:** Node.js · Express · PostgreSQL · EJS · bcrypt
[GitHub](https://github.com/surajshah20/ai-solutions)

</details>

<details>
<summary><b>Ledger</b> · personal finance dashboard · 2025</summary>

<br/>

Balance analytics, transaction CRUD, simulated role-based access and light/dark themes, in plain JavaScript. It has its own small reactive state store on top of localStorage instead of a framework, and Chart.js for cash flow, spending breakdowns and balance trends.

**Stack:** Vanilla JavaScript (ES6+) · HTML5 · CSS3 · Chart.js
[Live demo](https://finance-dashboardui.netlify.app/) · [GitHub](https://github.com/surajshah20/finance-dashboard)

</details>

<br/>

<img src="assets/t-skills.svg" width="100%"/>

<br/>

<p align="center"><img src="assets/skills.svg" width="100%" alt="Skills: frontend, backend, databases, testing, AI tools, tooling"/></p>

<br/>

<img src="assets/t-stack.svg" width="100%"/>

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,react,vite,html,css,tailwind,threejs,nodejs,express,postgresql,prisma,mongodb,vercel,githubactions,git,github,postman&perline=9" />
</p>

<br/>

<img src="assets/t-road.svg" width="100%"/>

<br/>

<p align="center"><img src="assets/roadmap.svg" width="100%" alt="Now, next and always"/></p>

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

<p align="center"><a href="mailto:suraj27227@gmail.com"><img src="assets/contact.svg" width="100%" alt="Hiring a junior developer in Kathmandu? Email me."/></a></p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=surajshah20&style=flat-square&color=ff7a45&label=PROFILE+VIEWS" alt="views"/>
</p>
