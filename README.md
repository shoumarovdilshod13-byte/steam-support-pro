# Freebuff

**Turn your problem into a professional support request.**

Freebuff is an AI-powered assistant that helps Steam users create clear, professional, and well-structured support requests. It asks only the necessary questions, detects missing information, and generates a polished request you can copy and submit to Steam Support yourself.

> Freebuff is an independent AI assistant and is not affiliated with Valve or Steam.

## Features

- 🎯 **Smart Issue Detection** — Select a category or describe your problem in any language
- 🧠 **Dynamic Questions** — AI asks only what matters for your specific issue
- ✅ **Missing Info Check** — Detects gaps before generating your request
- 📋 **Professional Requests** — Clean, structured support messages ready to copy
- 📊 **Quality Scoring** — Rates completeness, clarity, tone, and relevance
- 📱 **Fully Responsive** — Works on desktop, tablet, and mobile
- 🌙 **Dark Glassmorphism UI** — Premium dark interface with glass effects

## Tech Stack

- [Next.js 16](https://nextjs.org/) (App Router)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- React 19

## Getting Started

### Prerequisites

- Node.js 18+
- npm, yarn, or pnpm

### Install

```bash
git clone https://github.com/your-username/freebuff.git
cd freebuff
npm install
```

### Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment Variables

Copy the example file and add your API keys (optional — works in demo mode without them):

```bash
cp .env.example .env.local
```

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_AI_API_KEY` | API key for the AI service (OpenAI, Claude, etc.) |

The app works fully in **demo mode** with a mock AI engine when no API key is configured.

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Import the repository on [vercel.com/new](https://vercel.com/new)
3. Deploy — no configuration needed

### Other Platforms

```bash
npm run build
npm start
```

## Project Structure

```
src/
├── app/                    # Pages (Next.js App Router)
│   ├── page.tsx            # Landing page
│   ├── dashboard/          # Dashboard
│   ├── request/            # Support request creation flow
│   └── history/            # Request history
├── components/
│   ├── ui/                 # Reusable UI (GlassCard, Button, Toast, etc.)
│   ├── layout/             # Navbar, Footer
│   ├── landing/            # Hero, HowItWorks, TrustSection
│   ├── request/            # IssueSelect, SmartQuestions, Analysis, etc.
│   └── dashboard/          # RecentRequests
├── lib/
│   ├── ai/                 # AI engine (mock for demo)
│   ├── data/               # Issue categories, questions
│   └── store/              # Client-side state (React Context)
└── types/                  # TypeScript types
```

## Product Safety

- ❌ Not official Steam Support
- ❌ Cannot contact Steam automatically
- ❌ Cannot guarantee account recovery
- ❌ Cannot bypass Steam security
- ❌ Never fabricates information
- ✅ Helps you write clearer requests

## License

MIT
