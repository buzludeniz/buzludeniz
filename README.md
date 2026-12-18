<img src="fetch.svg" alt="A terminal window runs fastfetch. On the left is a dot portrait of Alexander the Great. On the right are Deniz's details: first year at the University of Victoria, based in Victoria, BC, software developer at Leanpub, earlier internships at IMB and Kineton, the projects skeinwise, quantview and devkit, upstream work on swift-foundation, ccluster, ruby-lsp, stickler and cyclonedx, interests in football, history and quantitative finance, the languages Albanian, English, German and French, and his email and LinkedIn.">

## Hi, I'm Deniz

I'm a first-year student at the University of Victoria and a software developer at **Leanpub**, in Victoria, BC, Canada. At work I ship fixes and features to a production Ruby on Rails platform, test-first. The rest of the time I build my own tools and small products, mostly in TypeScript and Python, and I fix bugs upstream in the open-source tools I use.

**Website:** [denizikili.vercel.app](https://denizikili.vercel.app). It is a study over Victoria's harbour, with a small computer on the desk that holds my work.

**LinkedIn:** [linkedin.com/in/deniz-ikili](https://www.linkedin.com/in/deniz-ikili)

**Email:** [denizalbania@gmail.com](mailto:denizalbania@gmail.com)

### Where I've worked

| Role & Company | When | What I did |
| --- | --- | --- |
| **Software Developer**<br>Leanpub (Ruboss Technology Corp.), Victoria, BC | Nov&nbsp;2026–&#8288;present | Ship test-first features and fixes across the production Ruby on Rails and Remix platform, and keep its CI reliable. |
| **Intern**<br>IMB (Instituti i Modelimeve në Biznes), Tirana | Oct&nbsp;2025–&#8288;Mar&nbsp;2026 | Built and deployed a full-stack Next.js and Firebase app to Google Cloud App Engine as the placement's capstone. |
| **Programmer (internship)**<br>Kineton Albania, Tirana | Jun&nbsp;2024–&#8288;Jun&nbsp;2025 | Ranked first of 40+ interns and was offered a full-time role. Built a Vue.js HR module used by teams of 50 to 200 people. |

### What I'm building now

**[Skeinwise](https://github.com/buzludeniz/skeinwise)**, a second brain that
organises itself. It gathers your AI conversations (ChatGPT, Claude, Gemini,
Claude Code, Codex) and your notes into one dated record on your own computer.
A small AI model running on your machine tags, files and links them in the
background, without changing a word you wrote. You can explore the result as a
3D brain, ask it questions in plain words, or lend it to your AI tools as
long-term memory over MCP.

It's on npm. Try it on a demo record:

```sh
npx skeinwise demo
```

### About me

- **I cross-check numbers with a second, deterministic method**, like put-call parity for option prices, or recomputing an AI's risk score in code.
- **I want software to be honest with its users:** a dash when data is missing, never a made-up value, and every AI change labelled so it can be undone.
- **I keep people's data on their own machine.** Skeinwise and quantview are local first.
- **I write the test first.** Every project below runs its tests in CI on each push to `main`.

### Selected projects

| Project | What it is | Stack |
| --- | --- | --- |
| [skeinwise](https://github.com/buzludeniz/skeinwise) | A second brain that organises itself from your AI chats and notes, local first; works with no AI or a small local model | TypeScript, Node.js, SQLite, MCP, llama.cpp / Ollama |
| [devkit](https://github.com/buzludeniz/devkit) | Developer productivity CLI with a built-in maintenance agent that implements backlog items test-first and opens a PR for review | TypeScript, pnpm workspaces, Vitest, GitHub Actions |
| [quantview](https://github.com/buzludeniz/quantview) | Local-first quant research desktop app for equities, rates and options, with data stored in DuckDB | Python, DuckDB, PyQt6 |
| [black_scholes_model](https://github.com/buzludeniz/black_scholes_model) | European option pricing with Greeks, implied volatility and a Monte Carlo cross-check, behind a Python API, CLI and GUI | Python, NumPy, pytest |
| [Nimbus Weather](https://github.com/buzludeniz/weather_app) (`weather_app`) | A forecast web page and phone app built around one rule: "never show a number the provider did not send" | TypeScript, Express, PostgreSQL, Redis, React Native (Expo) |

<details>
<summary>More projects & hackathon prototypes</summary>

| Project | What it is | Stack |
| --- | --- | --- |
| [dear-alex](https://github.com/buzludeniz/dear-alex) | A short self-distancing experience for university students after a setback | React, TypeScript, FastAPI |
| [pocket-trainer](https://github.com/buzludeniz/pocket-trainer) | Role-based corporate training prototype built for a hackathon | React, Vite, Recharts, Three.js |
| [AuditAI.Al](https://github.com/buzludeniz/AuditAI.Al) | Tax-risk checker for Albanian businesses: upload an e-Faktura CSV and get a risk score and report from Gemini | React, TypeScript, Vite, Tailwind CSS, Gemini API |

</details>

### Open-source contributions

When a tool I use has a bug I can fix, I send the fix upstream.

Merged:

- **Swift Foundation:** [count `.nth` weekdays within the year in yearly recurrence rules](https://github.com/swiftlang/swift-foundation/pull/2467)
- **NVIDIA ccluster:** [pin the Kaizen UI stylesheets by sha256](https://github.com/NVIDIA/ccluster/pull/345) and [run the UI build in `make pre-commit` only when the UI changed](https://github.com/NVIDIA/ccluster/pull/346)
- **CycloneDX Python library:** [add the correctly spelled `ExternalReferenceType.RFC_9116`](https://github.com/CycloneDX/cyclonedx-python-lib/pull/1082)

Under review:

- **Ruby LSP (Shopify):** [use the negotiated position encoding for request positions](https://github.com/Shopify/ruby-lsp/pull/4286)
- **Stickler (AWS Labs):** [check work done, not wall-clock time, in two tests](https://github.com/awslabs/stickler/pull/741) and [fit the Best Practices and Agentic Development docs to the code](https://github.com/awslabs/stickler/pull/742)
- **swift.org:** [add arm64 links to previous Windows snapshots](https://github.com/swiftlang/swift-org-website/pull/1611)
- **Swift Evolution metadata extractor:** [check that a proposal's title doesn't include its proposal ID](https://github.com/swiftlang/swift-evolution-metadata-extractor/pull/155)

### Outside code

- **Sport:** Director of Sports for the UVic Engineering and Computer Science Students' Society.
- **History:** I wrote [*Merit Under Empire*](https://leanpub.com/mue_napoleon) (Leanpub, 2026), a short history of Napoleon's lycées and the Legion of Honour.
- **Community:** member of the Victoria Youth Advisory Council.
- **Awards:** WECS Hackathon, 1st place solo (2026). Winter Tech Festival, 1st place with SecuLinux, leading a team of 4 (2025/26). Red Bull Basement, 6th of 150+ (2026). Gold Medal, Albanian national exams (2026).
- **Languages:** Albanian (native), English (C1), German (A2), French (A2).
- **Certification:** EC-Council Ethical Hacking Essentials.

To work on something together, email me at [denizalbania@gmail.com](mailto:denizalbania@gmail.com), open an issue on any of my repositories, or message me on [LinkedIn](https://www.linkedin.com/in/deniz-ikili).

---

<sub>Card portrait: Alexander the Great, drawn in dots from <a href="https://commons.wikimedia.org/wiki/File:Bust_Alexander_BM_1857.jpg">Bust Alexander BM 1857.jpg</a>, a marble head in the British Museum photographed by Jastrow (2006), public domain. Card font: a subset of DejaVu Sans Mono. Card and site design inspired by <a href="https://www.ivanluo.xyz/">Ivan Luo's ivanluo.xyz</a>.</sub>
