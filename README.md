## Avram Stern

Senior full stack engineer in San José, Costa Rica (UTC-6, remote). At Gorilla Logic I build and operate production TypeScript, React, Next.js, and Node.js systems for US and international product teams — spanning Stripe/3D Secure payments, OAuth 2.0 single sign-on, production releases, and incident root-cause analysis.

I use AI coding agents every day. I write the brief, run agents in parallel, gate their output with the compiler, linter, and tests, and review every change before it ships. Behind that are 10+ years of software engineering, the first six in creative engineering for brands like American Express and PlayStation.

Most of my professional work lives in private repositories. What's here is personal work.

### Projects

- [pii-gate](https://github.com/stern9/pii-gate) masks names, SSNs, and card numbers in prompts before they reach an LLM API, then restores them in the reply and tool calls. Zero runtime dependencies. [Live demo](https://pii-gate.vercel.app)
- [jev-bench](https://github.com/stern9/jev-bench) scores 11 API and local models on 72 labeled decisions: accuracy, latency, calibration, and cost, with the same questions and scoring code for every model.
- [community-lens](https://github.com/stern9/community-lens) analyzes WhatsApp community exports with Python and SQLite on your own machine. The raw chat never leaves the disk.
- [fair-wrapped](https://github.com/stern9/fair-wrapped) is the year-in-review site built on that data: static, zero runtime dependencies, strict CSP. [Live site](https://fair-wrapped-2026.pages.dev/)
- [dirsize](https://github.com/stern9/dirsize) and [dupes](https://github.com/stern9/dupes) are Rust CLIs. `dirsize` scans 153,000 files in 0.27 s, against 0.64 s for `du`. `dupes` found 44,246 duplicates across 151,197 files in 2.5 s.
- [typed-env](https://github.com/stern9/typed-env) validates environment variables against a schema and returns a typed config. On npm as `@stern9/typed-env`.
- [stern9.dev](https://github.com/stern9/stern9.dev) is the code behind my site, including the CI deploy with health check and rollback.

### Writing

- [Explaining an auth change to my team with an AI skill](https://stern9.dev/blog/explaining-auth-changes-with-an-ai-skill)
- [Jev against ten LLMs on 72 decisions](https://stern9.dev/blog/benchmarking-jev-against-claude)
- [Rust might be the best language to hand to an AI agent](https://stern9.dev/blog/rust-for-ai-agents)
- [11,591 messages, 171 sessions: shipping FAIR.CR Wrapped 2026](https://stern9.dev/blog/fair-cr-wrapped-2026)

[Résumé](https://stern9.dev/resume) · [Blog](https://stern9.dev/blog) · [LinkedIn](https://www.linkedin.com/in/stern9/) · [X](https://x.com/avramstern)
