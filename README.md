# Stephen Booysen

I build software that is meant to be used, not just demoed. Most of my work is on NooblyJS, an open-source family of Node.js services and applications, and on a set of solutions I build to run my own businesses and life. I work across backend services, hosting platforms, AI tooling and small games, and I use AI coding assistants (mainly Claude Code) for a lot of the day-to-day work.

## What I work on

| Area | Repositories | What it is |
|---|---|---|
| **Backend framework** | [nooblyjs-core](https://github.com/StephenBooysen/nooblyjs-core) | A modular Node.js framework of singleton services: caching, logging, data, files, queueing, scheduling, search, workflow, auth, metrics, an AI service and an MCP server, with dashboards and OpenAPI docs. The most actively developed repository. |
| **Software factory (KombuisCo)** | [kombuisco-coza](https://github.com/StephenBooysen/kombuisco-coza) | A software factory for the engineering lifecycle (idea to product package, design, build, go-live and operate), where AI teammates draft and people decide. One host, one process and one frame, with apps for product, design, the factory line, infrastructure, security, operations and digital teammates. Renamed from NooblyJS AI on 2026-12-05. |
| **Hosting platform (KraalCo)** | [kraalco-coza](https://github.com/StephenBooysen/kraalco-coza) | A self-service hosting platform in the Heroku and Render family: sign up, connect GitHub, and get a live service that redeploys on every push, with CPU, memory and log views. Built on nooblyjs-core and the infrastructure, customer and payment accelerators. |
| **Kraal snapshot** | [kraal-baseline](https://github.com/StephenBooysen/kombuisco-coza) | A local copy of the software factory as it was when it was called Kraal (2026-12-05 to 2026-12-08). Kept as a baseline for comparison. |
| **Personal suite (Exclusivity Life)** | [leefco-coza](https://github.com/StephenBooysen/leefco-coza) | Five local-first apps for running one's own life: goals and habits, learning, nourishment, personal finance and a vetted membership club. Each package runs on Node.js with no external infrastructure. |
| **Games** | [speelco-coza](https://github.com/StephenBooysen/speelco-coza) | Experiments in game and simulation design: chess, tic-tac-toe, a moon lander, a space miner and trader, a farming game, a dungeon crawler, a first-person shooter and more, in one npm workspace. |
| **Applications** | [nooblyjs-apps](https://github.com/StephenBooysen/nooblyjs-apps) | Workspace for the NooblyJS applications: the AI harness (`noobly`) and desktop app, plus a blog, a CMS and a wiki. |
| **Accelerators** | [nooblyjs-accl](https://github.com/StephenBooysen/nooblyjs-accl) | Library packages that a host app mounts: analytics, commerce, customers, infrastructure (Noobly Cloud, on a mock cloud) and payments. |
| **Earlier platform** | [nooblyjs](https://github.com/StephenBooysen/nooblyjs) | The earlier NooblyJS applications platform, now reduced to its branding and styling layer. |

## Repositories at a glance

- **nooblyjs-core**: Modular Node.js services with the singleton pattern, multiple storage and cache providers, sessions, API keys and OAuth, workflow orchestration, RAG and vector search, a unified AI module (one API for Anthropic, OpenAI-compatible servers, Bedrock, Vertex AI and Azure), an MCP server and a developer CLI.
- **kombuisco-coza**: One npm install and one `npm start` serves the whole factory at `127.0.0.1:11001`. Each app is mounted inside the host; there is no separate server per app. Needs Node 24 and `nooblyjs-core` checked out beside it.
- **kraalco-coza**: Hosting platform with its own `npm start` on port 11010, `npm test` running offline on a mock cloud, and a Playwright UI suite. Needs Node 22.12 or later.
- **kraal-baseline**: Snapshot of the software factory under its Kraal name, with the same remote as kombuisco-coza.
- **leefco-coza**: Five packages under `packages/`: `goals` (SQLite), `learning` (Electron, with a Chrome capture extension), `nourishment`, `social` and `wealth`. Each runs with `npm run dev` from its own folder.
- **speelco-coza**: npm workspace of game prototypes; the root `npm install` installs them all.
- **nooblyjs-apps**: Workspace of the AI harness, AI desktop, blog, CMS and wiki apps. Node 24 for the AI apps.
- **nooblyjs-accl**: Workspace of accelerator packages and their example app, with a roadmap for each.
- **nooblyjs**: Earlier applications platform (styling layer only).

## How I work

- **Small, local-first systems.** I prefer apps that run on a laptop with no external infrastructure, and I'm happy to put that in one file if it fits.
- **Documentation alongside code.** Most repositories keep steering documents, roadmaps, design notes and ADRs next to the code (under `.claude/`), and the AI assistants read them.
- **Tests and tooling.** Core ships a test kit and an OpenAPI document; the factory and KraalCo run their test suites offline with one command.
- **AI-assisted development.** I use Claude Code and related assistants on most projects, with repository-level guidance files (`CLAUDE.md`, `.claude/`) that describe how work should be done.

## Getting started

The workspace for these repositories is set up with the scripts in this repository:

```bash
git clone git@github.com:StephenBooysen/StephenBooysen.git
cd StephenBooysen
./setup-nooblyjs.sh   # clones and installs the NooblyJS repositories and the solutions above
```

`setup-nooblyjs.sh` clones into the folder above this one and runs `npm install` in each NooblyJS repository and in kombuisco-coza, kraalco-coza, speelco-coza and leefco-coza. Several projects expect `nooblyjs-core` to be checked out next to them, so keep the folders side by side.

Then follow the README in each project for its own settings (for example `.env.example` files and seed data).

## Contact

Open an issue on any of the repositories above, or get in touch through my GitHub profile.
