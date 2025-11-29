# Later – BNPL for Indie SaaS

Let any maker offer "Pay in 4" with one line of code.

Live: https://slice.so  
Widget: `<script src="https://slice.so/widget.js" data-product-id="prod_123"></script>`

## Features
- 4 interest-free payments
- No redirects — checkout stays on your site
- White-label ready
- Built with Next.js 15, Stripe, Prisma, BullMQ

## Tech Stack
- Next.js 15 + React Server Components
- TypeScript + Zod
- Prisma + PostgreSQL
- Stripe + Webhooks
- BullMQ + Redis (scheduled charges)
- Clerk Auth + Organizations
- Tailwind + shadcn/ui

## Quick Start
```bash
git clone https://github.com/yourname/slice-bnpl.git
cd slice-bnpl
cp .env.example .env
# fill keys
npx prisma db push
npm run dev