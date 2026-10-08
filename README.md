# FrontOps AI: website

Marketing site for **FrontOps AI**, an AI customer-operations assistant for small businesses in Albania and the region. The product connects to WhatsApp, Instagram, Messenger and a business's website to answer enquiries, qualify leads and organise requests, handing off to a human when needed.

This repository contains the public website only (product, solutions, pilot programme, about and contact pages), not the agent itself.

## Features

- Bilingual (English / Albanian) routing via `src/app/[lang]` and middleware-based locale detection
- Dictionaries in `src/lib/i18n/en.json` and `src/lib/i18n/sq.json`
- Animated sections (Framer Motion): problem, before/after, how it works, voice AI, integrations, sectors
- Pilot-programme and early-access pages

## Stack

Next.js (App Router) · React · TypeScript · Tailwind CSS · Framer Motion

## Run locally

```bash
npm install
npm run dev     # then open http://localhost:3000
```
