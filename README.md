# Stacks x402 Jobs

A decentralized marketplace for pay-per-use AI services ("skills") using the x402 HTTP 402 payment protocol on the Stacks blockchain. Users and AI agents discover, pay for, and execute automated tasks with STX micropayments — no subscriptions, API keys, or accounts required.

## Features

- Pay-per-use AI skills with STX micropayments
- x402 HTTP 402 payment protocol integration
- Stacks wallet support (Hiro, Leather, Xverse)
- No accounts, subscriptions, or API keys needed
- 5 launch skills available out of the box

## Tech Stack

- **Framework:** Next.js 16 (App Router, React 19)
- **Styling:** TailwindCSS + shadcn/ui
- **Language:** TypeScript (strict mode)
- **Blockchain:** Stacks (STX payments via `x402-stacks` SDK)
- **Wallet:** `@stacks/connect`
- **Database:** Supabase (PostgreSQL)
- **Hosting:** Vercel

## Available Skills

| Skill | ID | Price |
|-------|----|-------|
| Whale Tracker | `whale-tracker` | 0.1 STX |
| Content Craft | `content-craft` | 0.25 STX |
| Stacks Scout | `stacks-scout` | 0.5 STX |
| Profile Pro | `profile-pro` | 2 STX |
| Meme Radar | `meme-radar` | 0.1 STX |

## Getting Started

### Prerequisites

- Node.js 18+
- A Stacks wallet browser extension (Hiro, Leather, or Xverse)
- Supabase project
- OpenAI API key (for content skills)

### Installation

```bash
cd client
npm install
```

### Environment Variables

Create a `.env.local` file in the `client` directory:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
OPENAI_API_KEY=your_openai_api_key
NEXT_PUBLIC_STACKS_NETWORK=testnet
```

### Run Development Server

```bash
cd client
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Payment Flow

```
Client → GET /api/skills/{id}
Server → 402 + payment-required header
Client → Signs STX tx via wallet (does NOT broadcast)
Client → Retries with payment-signature header
Server → POST /settle to facilitator
Facilitator → Broadcasts to Stacks, confirms
Server → 200 + result
```

## Testnet Faucet

Need testnet STX? Visit the [Hiro Testnet Faucet](https://explorer.hiro.so/sandbox/faucet?chain=testnet).

## License

MIT
