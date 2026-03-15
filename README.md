# ⚔️ Claude Forge v2

**The RPG character builder for Claude AI personas. Build companions, forge system prompts, deploy anywhere.**

![Version](https://img.shields.io/badge/version-2.0.0-f8d038?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square)
![Prisma](https://img.shields.io/badge/Prisma-PostgreSQL-2D3748?style=flat-square)
![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=flat-square)
![Auth](https://img.shields.io/badge/NextAuth-OAuth+Credentials-blue?style=flat-square)

---

## 🏗 What's in v2

| Feature | v1 | v2 |
|---------|----|----|
| Auth system | ❌ | ✅ Credentials + Google OAuth |
| Database | ❌ Local only | ✅ PostgreSQL via Prisma |
| Cloud roster sync | ❌ | ✅ Per-user, persistent |
| Stripe payments | ❌ | ✅ Pro ($9) + Team ($29) |
| Usage limits | ❌ | ✅ Per-plan forge limits |
| Email system | ❌ | ✅ Transactional via Nodemailer |
| Quick Forge | ❌ | ✅ One-tap random character |
| Email capture | ❌ | ✅ Post-equip overlay |
| Draft auto-save | ❌ | ✅ localStorage per session |
| Move tooltips | ❌ | ✅ Hover/press to reveal |
| Analytics | ❌ | ✅ Event tracking per user |
| Dashboard | ❌ | ✅ Stats + roster management |
| Pricing page | ❌ | ✅ Full freemium UI |

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL database (Supabase free tier works perfectly)
- Anthropic API key
- Stripe account (for payments — can skip for MVP)

### 1. Clone & install

```bash
git clone https://github.com/YOUR_USERNAME/claudeforge.git
cd claudeforge
npm install
```

### 2. Set up database (Supabase — recommended)

1. Go to [supabase.com](https://supabase.com) → New project
2. Settings → Database → Copy "Transaction mode" URI → `DATABASE_URL`
3. Copy "Session mode" URI → `DIRECT_URL`

### 3. Configure environment

```bash
cp .env.example .env.local
# Fill in all values — see comments in .env.example
```

Minimum required to run locally:
```
DATABASE_URL=...
DIRECT_URL=...
ANTHROPIC_API_KEY=sk-ant-...
NEXTAUTH_SECRET=<run: openssl rand -base64 32>
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_URL=http://localhost:3000
```

### 4. Initialize database

```bash
npm run db:push      # Push schema to DB
npm run db:seed      # Create demo user + showcase characters
```

### 5. Run

```bash
npm run dev
# → http://localhost:3000
```

Demo login: `demo@claudeforge.app` / `demo1234`

---

## 🗂 Project Structure

```
claudeforge/
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/   # NextAuth handler
│   │   ├── characters/           # Character CRUD
│   │   ├── claude/               # Anthropic API proxy + rate limiting
│   │   ├── stripe/
│   │   │   ├── checkout/         # Create Stripe checkout session
│   │   │   └── webhook/          # Handle Stripe events
│   │   └── user/
│   │       ├── signup/           # Credentials signup
│   │       └── email-capture/    # Post-equip email capture
│   ├── auth/
│   │   ├── signin/               # Sign in page
│   │   └── signup/               # Sign up page
│   ├── dashboard/                # User dashboard (SSR)
│   ├── forge/                    # Main game (client)
│   ├── pricing/                  # Pricing page
│   ├── layout.tsx                # Root layout + SessionProvider
│   └── globals.css
├── components/
│   └── auth/SessionProvider.tsx  # Client session wrapper
├── lib/
│   ├── auth.ts                   # NextAuth config + plan limits
│   ├── analytics.ts              # Event tracking
│   ├── email.ts                  # Transactional email
│   ├── prisma.ts                 # Prisma singleton
│   └── stripe.ts                 # Stripe config + helpers
├── prisma/
│   ├── schema.prisma             # Full database schema
│   └── seed.ts                   # Demo data seeder
├── types/
│   └── next-auth.d.ts            # Extended session types
├── middleware.ts                 # Route protection (dashboard)
├── .env.example                  # All env vars documented
└── vercel.json                   # Deployment config
```

---

## 🌍 Deploy to Production

### Vercel (recommended)

```bash
npm i -g vercel
vercel
```

Set all environment variables in Vercel dashboard → Settings → Environment Variables.

For production, update:
- `NEXTAUTH_URL` → your domain (e.g. `https://claudeforge.app`)
- `NEXT_PUBLIC_URL` → same domain
- Stripe: use live keys (not test keys)
- Google OAuth: add production redirect URI

### Stripe Setup

1. Create products in [Stripe Dashboard](https://dashboard.stripe.com):
   - **Claude Forge Pro** — $9/month recurring
   - **Claude Forge Team** — $29/month recurring
2. Copy price IDs → `STRIPE_PRO_PRICE_ID` and `STRIPE_TEAM_PRICE_ID`
3. Set up webhook → Dashboard → Webhooks → Add endpoint:
   - URL: `https://yourdomain.com/api/stripe/webhook`
   - Events: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`
4. Copy webhook secret → `STRIPE_WEBHOOK_SECRET`

Local webhook testing:
```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

### Google OAuth Setup

1. [console.cloud.google.com](https://console.cloud.google.com) → New project
2. APIs & Services → Credentials → Create OAuth 2.0 Client ID
3. Authorized redirect URIs:
   - `http://localhost:3000/api/auth/callback/google` (dev)
   - `https://yourdomain.com/api/auth/callback/google` (prod)
4. Copy Client ID + Secret → `.env.local`

---

## 📊 Plan Limits

| Feature | Free | Pro ($9/mo) | Team ($29/mo) |
|---------|------|-------------|---------------|
| Forges/day | 3 | Unlimited | Unlimited |
| Roster slots | 5 | 50 | 200 |
| Public characters | 2 | Unlimited | Unlimited |
| Share card watermark | Yes | No | No + Custom branding |
| Team seats | — | — | 5 |

---

## 🗺 Roadmap

- **v2.1** — Public character marketplace + share pages
- **v2.2** — Character sharing cards (PNG render API)
- **v2.3** — Team shared roster + team analytics
- **v2.4** — Multi-model support (GPT-4, Gemini)
- **v3.0** — Character versioning + prompt A/B testing

---

## 📄 License

MIT — use commercially, modify, ship. Attribution appreciated.

---

*⚔️ Claude Forge v2 · Built with Next.js 14 + Prisma + Stripe + NextAuth · Powered by Claude Sonnet*
