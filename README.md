# FrontOps AI: pre-launch website for an AI customer-operations assistant

Marketing website for FrontOps AI, a planned assistant for small businesses in Albania and the region that would answer customer messages on WhatsApp, Instagram, Messenger and the business's website, qualify leads and hand over to a person when needed. The site explains the idea and collects pilot and early-access interest.

**Live site: https://frontops-ai.vercel.app** (English at `/en`, Albanian at `/sq`)

This repository is the website only. The assistant itself is not in this repo.

## What it does

| Page | Detail |
|---|---|
| Home | Hero, the problem (slow replies, missed messages), why not just ChatGPT, before and after, how it works, features, sectors, a mock-up of the dashboard, voice, integrations, the pilot offer, and the wider case |
| Product | What the assistant does, channel by channel |
| Solutions | Use cases by sector |
| Pilot | What pilot businesses get, and a sign-up form |
| About and contact | Background and a contact form |

## How it works

- **Two languages.** `src/middleware.ts` redirects `/` to `/en` or `/sq` from the browser's `Accept-Language`; every page lives under `src/app/[lang]/` and reads its text from `src/lib/i18n/en.json` or `sq.json`.
- **Sections as components.** Each home-page section is one file in `src/components/sections/` that takes its slice of the dictionary, so copy changes never touch layout code.
- **Motion.** Framer Motion for reveals, a typing effect for the rotating hero words; a marquee and spotlight cards in `src/components/ui/`.
- The contact and pilot forms show a confirmation on submit but are not connected to an email service or database yet, so nothing is sent.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Framer Motion, lucide-react. Deployed on Vercel.

## Run it

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
```
