## Hi, I'm Deniz 👋

I'm a developer in Victoria, BC, Canada. By day I do paid development work at
**Ruboss**. The rest of the time I build my own tools and small products,
mostly in TypeScript and Python, and I fix bugs upstream in the open-source
tools I use.

### What I'm building now

**[Skeinwise](https://github.com/buzludeniz/skeinwise)**, a second brain that
organises itself. It gathers your AI conversations (ChatGPT, Claude, Gemini,
Claude Code, Codex) and your notes into one dated record on your own computer.
A small AI model running on your machine tags, files and links them in the
background, without changing a word you wrote. You can explore the result as a
3D brain, ask it questions in plain words, or lend it to your AI tools as
long-term memory over MCP. Version 1.0 is out on npm; try it with `npx skeinwise demo`.

### About me

- **I like problems where getting the numbers right matters.** That's what
  pulled me into quantitative finance: I've written an options-pricing library
  and a local-first desktop app for market research.
- **I care about software being honest with its users.** My weather app shows a
  dash instead of a made-up value when the data isn't there, and Skeinwise
  labels everything its AI adds with the model and run that made it, so any
  run can be undone.
- **I keep people's data on their own machine.** Skeinwise and quantview are
  local first: your record and your research data stay on your computer.
- **I build things for people, not just for practice.** A short exercise that
  helps students get some distance from a setback. A training prototype built at
  a hackathon. A tax-risk checker for Albanian businesses.
- **I like automating my own workflow.** One of my repositories was built to
  maintain itself: an agent picks an item from its backlog, writes the test
  first, implements it and opens a pull request for me to review.
- **I ship with tests and CI.** All eight projects below run their test suites
  in GitHub Actions on every push to `main`.

### Selected projects

| Project | What it is | Stack |
| --- | --- | --- |
| [skeinwise](https://github.com/buzludeniz/skeinwise) | A second brain that organises itself from your AI chats and notes, local first; works with no AI or a small local model | TypeScript, Node.js, SQLite, MCP, llama.cpp / Ollama |
| [devkit](https://github.com/buzludeniz/devkit) | Developer productivity CLI with a built-in maintenance agent that implements backlog items test-first and opens a PR for review | TypeScript, pnpm workspaces, Vitest, GitHub Actions |
| [weather_app](https://github.com/buzludeniz/weather_app) | Nimbus Weather: a forecast web page and phone app built around one rule, "never show a number the provider did not send" | TypeScript, Express, PostgreSQL, Redis, React Native (Expo) |
| [black_scholes_model](https://github.com/buzludeniz/black_scholes_model) | European option pricing with Greeks, implied volatility and a Monte Carlo cross-check, behind a Python API, CLI and GUI | Python, NumPy, pytest |
| [quantview](https://github.com/buzludeniz/quantview) | Local-first quant research desktop app for equities, rates and options, with data stored in DuckDB | Python, DuckDB, PyQt6 |
| [dear-alex](https://github.com/buzludeniz/dear-alex) | A short self-distancing experience for university students after a setback | React, TypeScript, FastAPI |
| [pocket-trainer](https://github.com/buzludeniz/pocket-trainer) | Role-based corporate training prototype built for a hackathon | React, Vite, Recharts, Three.js |
| [AuditAI.Al](https://github.com/buzludeniz/AuditAI.Al) | Tax-risk checker for Albanian businesses: upload an e-Faktura CSV and get a risk score and report from Gemini | React, TypeScript, Vite, Tailwind CSS, Gemini API |

### Open-source contributions

When a tool I use has a bug I can fix, I send the fix upstream. Pull requests
under review:

- **Swift Foundation:** [count `.nth` weekdays within the year in yearly recurrence rules](https://github.com/swiftlang/swift-foundation/pull/2467)
- **Swift Evolution metadata extractor:** [check that a proposal's title doesn't include its proposal ID](https://github.com/swiftlang/swift-evolution-metadata-extractor/pull/155)
- **swift.org:** [add arm64 links to previous Windows snapshots](https://github.com/swiftlang/swift-org-website/pull/1611)
- **Ruby LSP (Shopify):** [use the negotiated position encoding for request positions](https://github.com/Shopify/ruby-lsp/pull/4286)
- **CycloneDX Python library:** [add the correctly spelled `ExternalReferenceType.RFC_9116`](https://github.com/CycloneDX/cyclonedx-python-lib/pull/1082)

### Tech I use

**Languages:** TypeScript, JavaScript, Python, SQL, Ruby, Swift, Java

**Front end:** React, React Native (Expo), Vite, Tailwind CSS, Material UI

**Back end and data:** Node.js / Express, FastAPI, SQLAlchemy, PostgreSQL, SQLite, Redis, DuckDB

**AI:** local models with llama.cpp and Ollama, MCP servers, agents that work test-first

**Testing and delivery:** Vitest, pytest, Jest, GitHub Actions, Docker

### Get in touch

I'm open to collaborating on interesting projects. The easiest way to reach me
is to open an issue on any of my repositories.
