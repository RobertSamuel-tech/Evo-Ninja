# Evo-Ninja

**DeveloperWeek New York 2026 — Hackathon Submission**
**Domain Roulette Track** · `clocks.works`

> **"Turn Every Hour Into an AI Workforce."**
>An autonomous system where AI agents learn,
create tools, and perform work continuously
throughout the day.

---

## Overview

**Evo-Ninja** is an autonomous AI workforce platform where time is not just measured — it is executed.

Deployed at **clocks.works**, Evo-Ninja reimagines what a clock can be. Instead of simply displaying the hour, it activates it. Each hour triggers a rotating cast of specialized AI agents that discover skills, generate scripts, execute tasks locally, and complete work — fully autonomously, without human intervention.

This is not a productivity app. This is time as infrastructure.

---

## The Problem

Modern AI assistants are reactive. They wait to be asked. They answer questions and then stop.

Meanwhile, repetitive work accumulates: data pipelines stall, research tasks are deferred, reports go unwritten, scripts age out of relevance. The cost is not dramatic — it is slow, invisible, and compounding.

The deeper issue: there is no system that treats time itself as a trigger for autonomous, intelligent work.

---

## The Solution

Evo-Ninja turns the clock into a scheduler for an AI workforce.

Every hour, a **Clock Scheduler** wakes an **Agent Orchestrator** that assigns the right specialized agent to the right task. Agents do not simply call an API — they:

- **Discover** which skills they need for the task at hand
- **Generate** new scripts on the fly if none exist
- **Execute** those scripts locally in a sandboxed session workspace
- **Learn** from results, adding successful scripts to a growing library
- **Complete** tasks end-to-end without waiting for a human to continue the loop

The result is a system that accumulates capability over time. The longer it runs, the more it can do.

---

## Why clocks.works

`clocks.works` is not a clock application. The domain is the thesis.

| What people expect | What clocks.works delivers |
|---|---|
| A clock that displays time | A clock that deploys AI agents |
| Passive time tracking | Active time execution |
| Reminders and alerts | Completed work |

**Time is the most universal resource.** Every organization has hours. Most waste them on tasks that could be automated if someone had the time to automate them. clocks.works closes that loop: the hours themselves do the automation.

The domain name makes the value proposition memorable in one word. It is domain-first product design.

---

## Key Features

- **Adaptive Agent Selection** — Evo evaluates each task and selects the best-fit agent persona in real time, not at configuration time
- **Dynamic Script Generation** — If no script exists for a task, an agent writes one; successful scripts are saved to a persistent library for future runs
- **Local-First Execution** — All scripts run in an isolated session workspace on the host machine; no data leaves without explicit permission
- **Self-Expanding Skill Library** — Each completed task potentially adds a new reusable capability to the system
- **Autonomous Completion Loop** — Agents run a predict → select → contextualize → execute loop until the goal is achieved, with no human in the loop required
- **Clock-Triggered Scheduling** — The scheduler activates agent runs on an hourly cadence, making the system proactive rather than reactive

---

## How It Works

Evo-Ninja's execution model is a four-step loop that runs continuously until a goal is resolved:

1. **Predict Next Step** — Evo analyzes the current state and makes an informed prediction about the optimal next action
2. **Select Best Agent** — Based on the prediction, the orchestrator selects the agent persona best suited to the task domain
3. **Contextualize Chat History** — Only the most relevant prior messages are surfaced, keeping the model focused and token-efficient
4. **Evaluate and Execute** — The agent executes a function, advances the task, and the loop begins again

### Agent Personas

| Agent | Domain |
|---|---|
| 📝 [Synthesizer](./packages/agents/src/agents/Synthesizer/index.ts) | Reading, analyzing, and summarizing text files and documents |
| #️⃣ [Csv Analyst](./packages/agents/src/agents/CsvAnalyst/index.ts) | Parsing CSV data, extracting key figures, and deriving insights |
| 🌐 [Researcher](./packages/agents/src/agents/Researcher/index.ts) | Searching the internet, comprehending sources, and reporting findings |
| 💻 [Developer](./packages/agents/src/agents/Developer/index.ts) | Architecting and building software, specialized in Python |

---

## Architecture

```mermaid
flowchart TD
    A([User Goal]) --> B[Clock Scheduler]
    B --> C[Agent Orchestrator]
    C --> D{Skill Discovery}
    D -->|Skill exists| E[Script Library]
    D -->|Skill missing| F[Script Generation]
    F --> E
    E --> G[Local Runtime\nSession Workspace]
    G --> H{Goal Achieved?}
    H -->|No — loop| C
    H -->|Yes| I[Results Dashboard]
    I --> J([Completed Work])
```

**Component Responsibilities:**

| Component | Role |
|---|---|
| Clock Scheduler | Triggers agent runs on hourly cadence |
| Agent Orchestrator | Routes goals to the right persona; manages the execution loop |
| Skill Discovery | Checks the script library; flags gaps for generation |
| Script Generation | Writes new scripts using the Developer agent when gaps are found |
| Script Library | Persistent, growing store of reusable task scripts |
| Local Runtime | Sandboxed session workspace; reads and writes only within `./sessions/` |
| Results Dashboard | Surfaces completed work, logs, and debug output |

---

## Demo Scenario

> **Goal:** "Every hour, find the top 3 trending AI research papers published today and save a summary report."

**What happens at clocks.works:**

1. `09:00` — Clock Scheduler fires
2. Orchestrator receives the goal; selects **Researcher** agent
3. Researcher searches for papers, discovers a CSV of results
4. Orchestrator selects **Csv Analyst** to extract the top 3 entries
5. Orchestrator selects **Synthesizer** to write the summary report
6. Scripts for each step are saved to the library
7. `10:00` — Clock fires again; steps 3–6 complete in a fraction of the time because all scripts already exist

After 24 hours: a complete research digest, generated with zero human effort.

---

## Startup Potential

| Signal | Evidence |
|---|---|
| Domain stickiness | `clocks.works` communicates the product in two words — time that works |
| Recurring value | Hourly execution means compounding output; the system earns its keep daily |
| Enterprise applicability | Any team with recurring data, research, or reporting tasks is an immediate customer |
| Extensibility | New agent personas can be added without touching the orchestration layer |
| Moat | A growing script library is a proprietary asset — every hour of use deepens it |

The pricing model writes itself: **compute hours for work hours**. Organizations pay for the hours their AI workforce is active, directly analogous to staffing costs — but at a fraction of the price and available around the clock.

---

## Technical Innovation

Evo-Ninja advances the state of autonomous AI in three concrete ways:

**1. Adaptive persona selection at runtime**
Most agent frameworks require the developer to pre-specify which agent handles which task. Evo evaluates the task at each step and re-selects the best persona. The workforce is fluid, not fixed.

**2. Self-writing and self-expanding skill library**
When an agent encounters a task for which no script exists, it writes one. That script is immediately available to all future runs. The system accretes capability automatically — no developer intervention required.

**3. Local-first, sandboxed execution**
All execution happens within a scoped `./sessions/` workspace. Scripts cannot read or write outside this boundary. This makes the system safe to deploy in sensitive environments where cloud-based code execution is not acceptable.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Agent Runtime | TypeScript / Node.js |
| Monorepo Management | Turborepo + Yarn Workspaces |
| UI | Next.js (browser app) |
| Database (UI) | Supabase (PostgreSQL) |
| Language Model | OpenAI API (GPT-4-class) |
| Web Search | SerpAPI |
| Benchmarking | Agent Protocol / agbenchmark |
| Containerization | Docker (Supabase local) |

---

## DeveloperWeek New York 2026

### Domain Roulette Challenge Alignment

The Domain Roulette challenge asks teams to build a compelling product concept around an assigned domain. `clocks.works` was not the obvious domain for an AI agent platform — and that is exactly what makes this submission strong.

The domain forced a reframing: instead of asking *"what does an AI agent do?"*, the question became *"what does a clock do?"* A clock triggers things. It marks the passage of time as meaningful intervals. That insight unlocked the core architecture: **the clock is the scheduler, and the scheduler drives an AI workforce**.

### Judging Criteria

| Criterion | How Evo-Ninja delivers |
|---|---|
| **Progress** | Fully functional autonomous agent loop with CLI and browser UI; installable and runnable from source today |
| **Concept** | Clear, memorable thesis — time as a workforce; domain name reinforces the concept without explanation |
| **Feasibility** | Production-grade TypeScript monorepo; real LLM integration; local execution already working; extensible agent architecture ready for new personas |

---

## Installation

### Prerequisites

- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Node.js](https://nodejs.org/en/download/package-manager#alpine-linux)
- [yarn](https://classic.yarnpkg.com/lang/en/docs/install/#debian-stable)
- [nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/agentcoinorg/evo.ninja

# 2. Create your environment file
cp .env.template .env
```

Open `.env` and set:

```env
OPENAI_API_KEY=sk-...
SERP_API_KEY=...        # https://serpapi.com
```

```bash
# 3. Use the correct Node version
nvm install && nvm use

# 4. Install dependencies and build
npm install -g yarn
yarn && yarn build
```

---

## Running Locally

### CLI

```bash
yarn start
```

**Arguments:**

| Flag | Description |
|---|---|
| `[goal]` | The goal for the agent to achieve |
| `-s, --session <name>` | Session name; files saved under `./sessions/<name>/` |
| `-t, --timeout <seconds>` | Hard timeout in seconds |
| `-d, --debug` | Emit debug logs to `./sessions/<name>/.evo/` |

All agent file reads and writes are sandboxed to `./sessions/`. A `chat.md` log inside `.evo/` provides a full markdown transcript of the agent's reasoning.

### UI (Browser)

Requires [Docker Desktop](https://docs.docker.com/get-docker/) running locally.

```bash
# From the project root, after installation
cd apps/browser

# Start the local Supabase instance (~3 min first run)
yarn db:start
```

Copy the output values into `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=<API URL from output>
SUPABASE_SERVICE_ROLE_KEY=<service_role key from output>
```

```bash
yarn dev
```

Open `http://localhost:3000`.

---

*Submitted to DeveloperWeek New York 2026 · Domain Roulette Track · clocks.works*
