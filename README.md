# AgentStackOS / GatiDesk (`airaos`)

A multi-tenant **AI Agent, Voice Receptionist, Visual Workflow Builder, and Sales OS** platform built with React, TypeScript, Vite, and Express.

## Overview

AgentStackOS (also branded as **GatiDesk**) provides a unified workspace for building, deploying, and managing AI agents, automated workflows, and voice/telephony receptionists across multiple tenants.

### Key Features
- **Agent Builder & AI Team Dashboard**: Create, configure, and toggle database-backed AI agents and multi-agent crews (`server/crewEngine.js`).
- **Visual Workflow Builder**: Node-based workflow editor powered by `@xyflow/react` and executed via `server/workflowEngine.js`.
- **Voice AI & Telephony**: Real-time voice/telephony integration using Twilio, WebSockets (`ws`), and Deepgram speech-to-text (`server/telephonyService.js`, `server/voiceProvider.js`).
- **Multi-Tenant Auth & Encrypted Vault**: Tenant-isolated authentication and AES-encrypted API key storage (`server/auth.js`, `server/vault.js`).
- **Admin & Super Admin Panels**: Tenant plan management, team management, and marketplace templates (including clinic, real estate, and general-purpose flows).
- **Sales OS & Payments**: Sales OS routes (`server/salesOsRoutes.js`) and PhonePe payment gateway configuration.

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite, `@xyflow/react`, `lucide-react`
- **Backend**: Node.js (`>=22.13.0`), Express, WebSockets (`ws`), Redis, Twilio
- **Storage**: Local JSON database (`server/db.json`) + optional Redis cache

## Project Structure

```text
├── src/                  # React + TypeScript frontend (components, auth, types)
├── server/               # Express backend, workflow/crew engines, telephony, vault, seed
├── public/               # Static assets & HTML docs
├── .env.example          # Environment variable template
├── local_setup_guide.md  # Local stack setup (WSL2, Docker, Dify, Cal.com, Chatwoot, n8n, etc.)
├── deploy_guide.md       # Deployment guide
├── Dockerfile            # Container build config
└── nginx.conf            # Nginx reverse proxy config
```

## Getting Started

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment**
   Copy `.env.example` to `.env` and fill in your API keys (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `DEEPSEEK_API_KEY`, `DEEPGRAM_API_KEY`, `ENCRYPTION_KEY`, `REDIS_URL`, `PHONEPE_*`).

3. **Seed database (optional)**
   ```bash
   npm run seed
   ```

4. **Run in development**
   ```bash
   npm run dev
   ```
   Starts both the Vite frontend and the Express backend (`server/index.js`).

## Available Scripts

- `npm run dev` — Run Vite dev server and Node backend concurrently
- `npm run build` — Type-check (`tsc -b`) and build production bundle
- `npm run server` / `npm start` — Start the Express backend (`node server/index.js`)
- `npm run seed` — Seed initial data (`node server/seed.js`)
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build

For full self-hosted stack setup and deployment instructions, see [`local_setup_guide.md`](./local_setup_guide.md) and [`deploy_guide.md`](./deploy_guide.md).
