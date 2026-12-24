<p align="center">
  <img src="./assets/bug-vs-dev.svg" width="100%" alt="A looping ink-and-moonlight duel beside Piyush Raj's profile card: a suited swordsman wearing Piyush's face fights BUG_4041 in the rain, lands a three-hit combo, ends it with kill -9 and gets EXIT 0." />
</p>

<p align="center">
  <strong>BACKEND SYSTEMS · REAL-TIME INFRASTRUCTURE · VOICE AI</strong>
</p>

I'm a Backend Developer, building backend systems and real-time products. I care about what happens beneath the interface: transport, state transitions, latency budgets, failure modes and the engineering decisions that make systems reliable.

## Selected work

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

- Real-time audio and voice systems: streaming STT/TTS, WebSockets, WebRTC and low-latency pipelines
- Backend and distributed systems: concurrency, state management, queues, caching and failure handling
- Systems observability: tracing, latency analysis, debugging and performance measurement
- Building and shipping products end to end

## Stack

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript, Python, SQL, C++. Learning Go |
| **Backend** | Node.js, Express, NestJS, FastAPI, WebSockets |
| **Frontend** | React, Next.js |
| **Data** | PostgreSQL, Prisma, Redis, BullMQ, Elasticsearch |
| **Infrastructure** | Linux, Docker, GitHub Actions |

## Contact

[Portfolio](https://piyushrajdev.github.io) · [LinkedIn](https://www.linkedin.com/in/piyush07raj/) · [Email](mailto:piyush.705039@gmail.com)

Open to backend, platform and software engineering roles.
