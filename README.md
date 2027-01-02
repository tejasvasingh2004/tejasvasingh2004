**Computer Engineering student at SGSITS Indore, class of 2028.** I build backend and AI-agent systems, and I fix bugs in the open-source tools I use.

[portfolio](https://portfolio-iex3.vercel.app) · [linkedin](https://linkedin.com/in/tejasva-singh-chouhan-859bab31a) · [leetcode](https://leetcode.com/u/tejasvasingh44) · [NeuroFlow live](https://tejasva-bci-cognitive-state-aware-m.vercel.app) · ![Profile views](https://hits.sh/github.com/tejasvasingh2004.svg?style=flat&label=profile%20views&color=f6f8fa&labelColor=f6f8fa)

### Open source

11 merged pull requests in 11 upstream projects; 5 have already shipped in a release.

Ordered by project size (GitHub stars, Jan 2027).

| Project | Stars | What I fixed | Shipped in |
|---|---|---|---|
| [Prometheus](https://github.com/prometheus/prometheus) | 69k | OVHcloud service discovery silently dropped every VPS that had a keymap set, because the API sends a string where the code expected a list ([#20394](https://github.com/prometheus/prometheus/pull/20394)). | [v3.17.0](https://github.com/prometheus/prometheus/releases/tag/v3.17.0) |
| [Meshery](https://github.com/meshery/meshery) (CNCF) | 12.9k | The server panicked when a remote provider URL could not be parsed; it now returns an error instead ([#22833](https://github.com/meshery/meshery/pull/22833)). | merged |
| [Violentmonkey](https://github.com/violentmonkey/violentmonkey) (userscript manager) | 9.4k | Update schedules with a step after a single value, such as `5/15`, ran only at that value; they now repeat to the end of the range ([#2822](https://github.com/violentmonkey/violentmonkey/pull/2822)). | merged |
| [undici](https://github.com/nodejs/undici) (Node.js HTTP client) | 7.9k | The DNS interceptor docs described `maxTTL` and `maxItems` differently from what the code does; rewrote them to match ([#6175](https://github.com/nodejs/undici/pull/6175)). | [v8.14.1](https://github.com/nodejs/undici/releases/tag/v8.14.1) |
| [Headlamp](https://github.com/kubernetes-sigs/headlamp) (Kubernetes SIGs) | 7.9k | Plugin and Azure CLI commands flashed console windows on Windows ([#8263](https://github.com/kubernetes-sigs/headlamp/pull/8263)). | [v0.47.0](https://github.com/kubernetes-sigs/headlamp/releases/tag/v0.47.0) |
| [Stylus](https://github.com/openstyles/stylus) (user styles extension) | 7.1k | Custom sites containing `**` did not match the pages they should; `**` now works the same as `*` ([#2328](https://github.com/openstyles/stylus/pull/2328)). | merged |
| [Tabularis](https://github.com/TabularisDB/tabularis) | 5.9k | The README generated for new plugins now states the minimum `just` version ([#1259](https://github.com/TabularisDB/tabularis/pull/1259)). | merged |
| [ImprovedTube](https://github.com/code-charity/youtube) | 4.8k | Subtitle-language and auto-dubbing settings were lost when the YouTube player loaded late; they now retry until it is ready ([#4415](https://github.com/code-charity/youtube/pull/4415)). | [v4.2400](https://github.com/code-charity/youtube/releases/tag/v4.2400) |
| [Hover Zoom+](https://github.com/extesy/hoverzoom) (browser extension, 300k users) | 2.1k | Added GoComics support: hovering a comic strip or badge now shows the full-size image instead of nothing ([#1884](https://github.com/extesy/hoverzoom/pull/1884)). | merged |
| [Reticle](https://github.com/reticlehq/reticle) | 1.4k | TanStack queries collided when part of the query key was an object ([#1833](https://github.com/reticlehq/reticle/pull/1833)). | merged |
| [RUXAILAB](https://github.com/ruxailab/RUXAILAB) | 0.2k | Returning study participants were asked for consent a second time ([#2591](https://github.com/ruxailab/RUXAILAB/pull/2591)). | [v3.0.0-beta.2](https://github.com/ruxailab/RUXAILAB/releases/tag/v3.0.0-beta.2) |

In review: Prometheus (4), undici (4), Perses (3), OpenCost (2), Headlamp, Meshery, Kyverno Chainsaw, Volcano, Cortex, OpenTelemetry and Jitsi Meet. [All my pull requests](https://github.com/search?q=author%3Atejasvasingh2004+is%3Apr+-user%3Atejasvasingh2004+-repo%3Anachiketkale24-png%2FEduTrack+-repo%3Apunit363%2Findhan-git&type=pullrequests).

### Things I built

- **[NeuroFlow](https://github.com/tejasvasingh2004/Tejasva_BCI_Cognitive-state-aware-multi-agent-system)**: an AI workspace and coding-agent platform in TypeScript. It routes each request across 6 execution strategies and several LLM providers, and a run on a crashed worker resumes elsewhere without repeating model calls. The coding agent has 27 schema-validated tools, runs in Docker/gVisor sandboxes, and changes code only after a person approves the diff. [Website](https://tejasva-bci-cognitive-state-aware-m.vercel.app) · [try the app](https://tejasva-bci-cognitive-state-aware-m-plum.vercel.app).
- **[meetAI](https://github.com/Sahil1337/meet-ai)**: turns meeting transcripts into a project memory you can ask questions: who committed to what, what is blocked, and which decision contradicts an earlier one. Every answer cites the transcript lines it came from, and extraction runs on a self-hosted Qwen model with no external API. I'm building its database and retrieval layer: PostgreSQL with pgvector, and hybrid BM25 + vector search.
- **[PetroTwin](https://github.com/tejasvasingh2004/indian_oil_limited_sih_2026)**: a well-to-surface digital twin for heavy-oil wells, built for Oil India's problem statement at Smart India Hackathon 2026. A 3D well model plus an optimizer for the steam cycle, pump plan and re-steam day. [Demo](https://indian-oil-limited-sih-2026.vercel.app).
- **[Traycer-mini](https://github.com/tejasvasingh2004/Ai_clone-traycer_project-)**: a TypeScript CLI that turns a task description into a plan, generates the code with an LLM (OpenAI, Claude or Groq), and shows every change as a diff you approve file by file. Approved changes are then checked with the TypeScript compiler and ESLint.
- **[CodeGuardian](https://github.com/tejasvasingh2004/Code_man)**: an OpenEnv environment that scores AI agents on code review. Each task (an off-by-one bug, a SQL injection, an async race condition) has three steps: find the issues, rate the risk, propose a fix. Each step is graded from 0 to 1. Includes an LLM agent that runs against it.
- **[A database engine in Java](https://github.com/tejasvasingh2004/Database_Project)**: written from scratch, with typed table schemas, a B+ tree index on record IDs, JSON storage on disk, and transactions that roll back to a snapshot if any step fails. A Spring Boot REST API and a browser query console sit on top.

### Now and before

- **Now:** building NeuroFlow, with open-source PRs in review at Prometheus, Meshery, undici and OpenTelemetry. Open to AI and backend internships for summer 2027.
- **Before:** research intern at MANIT Bhopal on BharatGen vision-language models (OCR and image-text pipelines for 21 Indian languages); backend and AI intern at InDhan Pay (Node.js, PostgreSQL, AWS SNS).
- **Competitions:** Amazon ML Challenge 2026, All-India Rank 507 of 34,000+ teams. Finalist, Mastercard Code for Change 3.0.

