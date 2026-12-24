<p align="center">
  <img src="./assets/bug-vs-dev.svg" width="100%" alt="A looping ink-and-moonlight duel beside Piyush Raj's profile card: a suited swordsman wearing Piyush's face fights BUG_4041 in the rain, lands a three-hit combo, ends it with kill -9 and gets EXIT 0." />
</p>

<p align="center">
  <strong>AI AGENTS · DATA INTEGRATIONS · BACKEND SYSTEMS · VOICE AI</strong>
</p>

I'm a software engineer building AI agents, data integrations and real-time backend systems. I care about what happens beneath the interface: messy input data, state transitions, latency budgets, failure modes and checking the numbers before anyone relies on them.

## Selected work

### [GST Recon Agent](https://github.com/PiyushRajDev/gst-recon-agent)

Compares a company's purchase books with its GSTR-2B tax statement, shows how much tax credit is at risk and why, and lets a finance team ask questions through a Claude agent.

- Reads Tally XML, CSV, Excel and GSTR-2B JSON, cleans messy columns, dates and amounts, and lists the rows it cannot read.
- Matching is done in SQL, not by AI. On 10 held-out synthetic datasets (10,179 documents) it paired and labelled 99.96% correctly.
- The agent has read-only tools, and code checks every rupee figure in its answers against the data.
- Python, FastAPI, pandas and SQLite, with a REST API, Docker and CI.

### [Vāk](https://github.com/PiyushRajDev/vak) · [Live demo](https://vak-amber.vercel.app/)

Real-time multilingual voice rooms. Everyone speaks their own language and hears other participants re-spoken in the language they chose, while original and translated captions keep the conversation visible.

- Streaming pipeline: microphone → Gnani Prisma speech recognition → Sarvam translation → Gnani Timbre speech synthesis → listener playback.
- Node.js + WebSockets backend with a Vite/React frontend.
- Supports 10 Indian languages plus English.

<p align="center">
  <img src="./assets/vak-trace.svg" width="100%" alt="Vāk streaming voice pipeline: microphone capture, speech recognition, translation, speech synthesis and listener playback." />
</p>

### [OASIX](https://github.com/PiyushRajDev/Oasix) · [oasix.in](https://oasix.in)

An early-stage AI marketing operator, meant to spot Instagram Reels trends for fashion brands in India and act on them. The product site and waitlist are live, and the product itself is in development.

### [SkillLighthouse](https://github.com/PiyushRajDev/slh)

Scores how ready a student developer is for engineering jobs, from their GitHub projects and coding profiles. The score comes from fixed rules, not an AI model, so it can be explained and reproduced.

- Analyses repositories in several languages through a BullMQ and Redis job queue, with retries and handling for GitHub's rate limits.
- TypeScript monorepo: Next.js frontend, REST API, background workers and a tested scoring engine on Postgres.

### [StyleSense](https://github.com/PiyushRajDev/trendy)

Fashion search and recommendations with NestJS, Postgres, Elasticsearch and Redis Streams.

- Found that the stream consumer's blocking read was holding up every cache request on the same Redis connection. A separate connection cut local cache reads from 1,958 ms to about 1 ms.
- Failed events are retried or moved to a dead-letter stream, tested against real Redis and Postgres.

### [Metaspace](https://github.com/PiyushRajDev/metaspace)

A 2D space where people build a room, walk around it together and talk over live audio and video. The server checks every move. Built with PixiJS, WebSockets, LiveKit and Postgres.

## Engineering interests

- AI agents on business data: tool use, guardrails and checking AI answers in code
- Finance integrations: Tally, GSTR-2B, Excel and CSV data, with cleaning, invoice matching and reconciliation
- Real-time audio and voice systems: streaming STT/TTS, WebSockets, WebRTC and low-latency pipelines
- Backend and distributed systems: concurrency, state management, queues, caching and failure handling
- Systems observability: tracing, latency analysis, debugging and performance measurement
- Forward deployed engineering: working with users to find the real problem, then building and shipping the answer end to end

## Stack

| Area | Tools |
|---|---|
| **AI** | Claude API (tool use), speech recognition, translation and speech synthesis APIs |
| **Languages** | TypeScript, JavaScript, Python, SQL, C++. Learning Go |
| **Backend** | Node.js, Express, NestJS, FastAPI, REST APIs, WebSockets |
| **Frontend** | React, Next.js |
| **Data** | PostgreSQL, SQLite, pandas, Prisma, Redis, BullMQ, Elasticsearch |
| **Infrastructure** | Linux, Docker, GitHub Actions |

## Contact

[Portfolio](https://piyushrajdev.github.io) · [LinkedIn](https://www.linkedin.com/in/piyush07raj/) · [Email](mailto:piyush.705039@gmail.com)

Open to forward deployed engineer (FDE), AI engineering, backend and software engineering roles.
