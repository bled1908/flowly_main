<div align="center">

# ⚡ Flowly

### *The Visual AI & Workflow Automation Engine for Next-Gen Applications*

[![Next.js](https://img.shields.io/badge/Next.js-15.5-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Inngest](https://img.shields.io/badge/Inngest-Durable_Execution-00E599?style=for-the-badge&logo=inngest&logoColor=black)](https://www.inngest.com/)
[![tRPC](https://img.shields.io/badge/tRPC-v11-2563EB?style=for-the-badge&logo=trpc&logoColor=white)](https://trpc.io/)
[![Prisma](https://img.shields.io/badge/Prisma-6.x-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[Features](#-key-features) •
[Architecture](#-architecture--tech-stack) •
[Getting Started](#-getting-started) •
[Environment Variables](#-environment-variables) •
[Project Structure](#-project-structure) •
[Scripts](#-available-scripts)

---

</div>

## 📖 Overview

**Flowly** is an enterprise-ready, open visual workflow automation platform designed to compose complex AI pipelines, event-driven integrations, and automated tasks. Powered by a node-based graph editor and backed by durable background execution, Flowly seamlessly bridges AI LLM providers with modern cloud APIs.

Whether you're triggering actions from webhooks, processing multi-step AI prompts with OpenAI, Anthropic, or Gemini, or syncing data with Discord and Slack, Flowly delivers reliable, fault-tolerant execution with full visibility.

---

## ✨ Key Features

- 🎨 **Visual Node Graph Editor**: Drag-and-drop workflow canvas built with `@xyflow/react`, supporting dynamic node connections, auto-layout, and real-time validation.
- 🤖 **Multi-LLM Native Orchestration**: Built-in support for Vercel AI SDK integrations:
  - OpenAI (GPT-4o, O-series)
  - Anthropic (Claude 3.5 Sonnet / Haiku)
  - Google Gemini (Gemini 1.5 Pro / Flash)
- ⚡ **Durable & Resilient Execution**: Powered by **Inngest** for step-by-step retry logic, state persistence, and background event handling without missing a execution step.
- 🔌 **Extensible Triggers & Actions**:
  - **Triggers**: Webhook / Manual, Stripe Events, Google Forms
  - **Actions**: HTTP Requests, AI Agents, Slack Notifications, Discord Webhooks
- 🔑 **Secure Credential Vault**: Encryption-at-rest (`cryptr`) for managing provider API keys per user workspace.
- 🔒 **Modern Authentication & Subscriptions**: Integrated with **Better Auth** for multi-provider sessions and **Polar.sh** for tier-based subscription monetization.
- 🚀 **Full-Type Safety**: End-to-end TypeScript safety across server actions, background events, and client UI with **tRPC v11** & **Zod**.
- 🛠️ **Next-Gen DX**: Pre-configured with `mprocs` for running local dev servers, Inngest CLI, and Ngrok tunnels concurrently in a single terminal.

---

## 🏗 Architecture & Tech Stack

Flowly is structured as a modern full-stack TypeScript mono-repo style application:

```
                  ┌───────────────────────────────────────────┐
                  │          Flowly UI (React 19)             │
                  │   React Flow Canvas + Tailwind CSS v4    │
                  └─────────────────────┬─────────────────────┘
                                        │ tRPC / React Query
                                        ▼
                  ┌───────────────────────────────────────────┐
                  │       Next.js 15 App Router Server        │
                  │   Better Auth | Polar.sh | Prisma ORM    │
                  └─────────────────────┬─────────────────────┘
                                        │ Inngest Events
                                        ▼
                  ┌───────────────────────────────────────────┐
                  │     Inngest Durable Execution Engine      │
                  │   Retries | Rate Limits | Step Execution  │
                  └─────────────────────┬─────────────────────┘
                                        │
             ┌──────────────────────────┼──────────────────────────┐
             ▼                          ▼                          ▼
      ┌──────────────┐           ┌──────────────┐           ┌──────────────┐
      │  OpenAI /    │           │ Stripe /     │           │ Slack /      │
      │  Anthropic / │           │ Google Forms │           │ Discord      │
      │  Gemini AI   │           │ Webhooks     │           │ Integrations │
      └──────────────┘           └──────────────┘           └──────────────┘
```

### Stack Breakdown

| Layer | Technology | Description |
|---|---|---|
| **Framework** | [Next.js 15 (Turbopack)](https://nextjs.org/) | App Router, Server Actions, React 19 |
| **Canvas / Graph** | [@xyflow/react](https://reactflow.dev/) | Drag-and-drop workflow canvas |
| **API & State** | [tRPC v11](https://trpc.io/) + [TanStack Query v5](https://tanstack.com/query/v5) + [Jotai](https://jotai.org/) | End-to-end type-safe API client & local state |
| **Execution Engine**| [Inngest](https://www.inngest.com/) | Durable functions, background jobs & event queues |
| **Database & ORM** | [PostgreSQL](https://www.postgresql.org/) + [Prisma 6](https://www.prisma.io/) | Relational storage for workflows, nodes & credentials |
| **Auth & Billing** | [Better Auth](https://www.better-auth.com/) + [Polar.sh](https://polar.sh/) | Multi-provider authentication and subscription tiering |
| **Lint & Formatting**| [Biome](https://biomejs.dev/) | Blazing fast code linting and formatting |
| **Monitoring** | [Sentry](https://sentry.io/) | Full-stack error telemetry & performance tracking |

---

## 🚦 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js**: `v20.x` or higher
- **Package Manager**: `npm` (v10+)
- **Database**: PostgreSQL instance (Local or hosted via Supabase / Neon / Render)
- **CLI Tools** (Optional but recommended):
  - [Inngest CLI](https://www.inngest.com/docs/cli) (`npm i -g inngest-cli`)
  - [Ngrok](https://ngrok.com/) for webhook tunnel testing

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/flowly.git
   cd flowly
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Copy `.env.example` to `.env` and fill in your values (see [Environment Variables](#-environment-variables)).
   ```bash
   cp .env.example .env
   ```

4. **Initialize Database**:
   Push the Prisma schema to your PostgreSQL database:
   ```bash
   npx prisma db push
   npx prisma generate
   ```

5. **Start Development Stack**:
   To run Next.js, Inngest CLI, and Ngrok simultaneously:
   ```bash
   npm run dev:all
   ```
   Or run standard dev server alone:
   ```bash
   npm run dev
   ```

6. **Access App & Dev Tools**:
   - 🌐 **Flowly Dashboard**: [http://localhost:3000](http://localhost:3000)
   - ⚡ **Inngest Dev Server**: [http://localhost:8288](http://localhost:8288)

---

## 🔐 Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Database & ORM
DATABASE_URL="postgresql://user:password@localhost:5432/flowly_db"

# Authentication (Better Auth)
BETTER_AUTH_SECRET="your-super-secret-key"
BETTER_AUTH_URL="http://localhost:3000"

# Secret Encryption (Vault for Credentials)
CREDENTIAL_ENCRYPTION_KEY="32-character-secret-key-goes-here"

# Durable Execution (Inngest)
INNGEST_EVENT_KEY="your-inngest-event-key"
INNGEST_SIGNING_KEY="your-inngest-signing-key"

# Monetization & Billing (Polar.sh)
POLAR_ACCESS_TOKEN="polar_at_..."
POLAR_ORGANIZATION_ID="your-polar-org-id"
POLAR_WEBHOOK_SECRET="polar_whsec_..."

# Development & Tunnels
NGROK_URL="https://your-ngrok-subdomain.ngrok-free.app"

# Monitoring (Sentry)
SENTRY_AUTH_TOKEN="your-sentry-token"
NEXT_PUBLIC_SENTRY_DSN="https://your-dsn@sentry.io/project"
```

---

## 📁 Project Structure

```text
flowly/
├── prisma/
│   └── schema.prisma          # Database models (Workflows, Nodes, Connections, Executions)
├── src/
│   ├── app/                   # Next.js App Router (Pages, API Routes, Layouts)
│   │   ├── (auth)/            # Auth routes (Login, Signup)
│   │   ├── (dashboard)/       # Dashboard & Visual Editor view
│   │   └── api/               # API endpoints (Inngest, tRPC, Webhooks)
│   ├── components/            # Shared UI components (Radix UI primitives, Buttons, Dialogs)
│   ├── features/              # Feature-driven modules
│   │   ├── auth/              # Auth state & provider integrations
│   │   ├── credentials/       # Encrypted credential manager
│   │   ├── editor/            # Workflow Canvas, custom React Flow nodes & edges
│   │   ├── executions/        # Real-time execution logs & status history
│   │   ├── subscriptions/     # Polar billing & tier gates
│   │   └── workflows/         # Workflow CRUD handlers
│   ├── inngest/               # Inngest functions, steps & channels
│   ├── trpc/                  # tRPC routers, procedures & context
│   └── lib/                   # Shared utilities (DB client, encryption, helpers)
├── mprocs.yaml                # Concurrent dev task launcher config
├── biome.json                 # Linter & Formatter rules
└── package.json
```

---

## 🛠 Available Scripts

In `package.json`, you'll find scripts configured for development, building, and code quality:

| Command | Action |
|---|---|
| `npm run dev` | Launch Next.js dev server with Turbopack |
| `npm run dev:all` | Start Next.js + Inngest CLI + Ngrok via `mprocs` |
| `npm run inngest:dev` | Launch local Inngest dev server dashboard |
| `npm run ngrok:dev` | Start Ngrok HTTP tunnel for local webhook testing |
| `npm run build` | Build production Next.js bundle |
| `npm run start` | Start production server |
| `npm run lint` | Run Biome check for linting & formatting errors |
| `npm run format` | Auto-format files using Biome |

---

## 🔄 Supported Workflow Nodes

| Node Type | Category | Capabilities |
|---|---|---|
| `INITIAL` / `MANUAL_TRIGGER` | Trigger | Manual manual trigger or execution start |
| `HTTP_REQUEST` | Action | Send custom HTTP API calls (GET, POST, PUT, DELETE) |
| `GOOGLE_FORM_TRIGGER` | Trigger | Listen to incoming Google Form submissions |
| `STRIPE_TRIGGER` | Trigger | Trigger workflow on Stripe events (Payment, Subscription) |
| `OPENAI` | AI Action | Execute GPT prompts with system prompts & temperature control |
| `ANTHROPIC` | AI Action | Execute Claude 3.5 Sonnet / Haiku inference |
| `GEMINI` | AI Action | Execute Google Gemini multimodal prompts |
| `SLACK` | Integration | Post messages or alerts to Slack channels |
| `DISCORD` | Integration | Send structured webhooks to Discord channels |

---

## 🛡️ Security & Encryption

- **Vault API Credentials**: User API keys for LLMs (OpenAI, Anthropic, Gemini) are never stored in plain text. They are encrypted at rest using AES-256-GCM via `cryptr`.
- **Durable Step Isolation**: Inngest functions execute steps in isolated environments with individual retry counts, preventing cascading failures.
- **CSRF & Webhook Signatures**: All incoming webhook triggers (Stripe, Google Forms) verify signatures before triggering execution flows.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

<div align="center">

Crafted with ❤️ for workflow automation builders.

</div>
