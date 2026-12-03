# Collably

**Local businesses meet local creators.**
Collably connects cafés, bakeries, salons and shops with Instagram and TikTok creators in the same city. Payments are held in escrow and released only when the post is approved; results are tracked automatically.

*Collably mette in contatto i negozi della tua città con i creator di Instagram e TikTok che vivono lì.*

## What's in this repository

| Folder / file | What it is |
|---|---|
| `index.html` | Clickable design of the app (business, creator and admin views). Open it in a browser. |
| `Collably-Flyer.pdf` | Advertising flyer (creators + businesses) |
| `docs/` | Design documents and pricing plans |
| `mobile/` | Expo (React Native) app |
| `supabase/` | Backend: database, security rules, Stripe payment functions |

---

# Collably

**Local businesses × micro‑influencers.** A mobile marketplace (iOS + Android) where cafés, restaurants, gyms and shops find verified Instagram & TikTok creators near them, send offers (cash or barter), pay safely through escrow and see the results of every post.

| | |
|---|---|
| **Mobile app** | React Native · Expo SDK 58 · TypeScript · Expo Router · NativeWind (Tailwind) |
| **Backend** | Supabase — Postgres + Row Level Security, Auth, Storage, Edge Functions |
| **Payments** | Stripe Connect (Express) — separate charges & transfers (escrow) |
| **Social data** | Instagram API with Instagram Login · TikTok Login Kit / Display API |
| **Business model** | 10% service fee on cash deals (business) · 5% on creator payouts · $9 flat fee per barter deal |

> All names, people and numbers in the app's demo data are fictional.

---

## Repository structure

```
.
├─ docs/                 Design documents (product, scope, flows, data model, stack, legal, roadmap, UI)
├─ mobile/               Expo app
│  ├─ src/app/           Routes (Expo Router): (auth) (onboarding) (brand) (creator) creator/ offer/ deal/ settings
│  ├─ src/components/    ui/ (design system) · domain/ (cards, timeline, fees…) · screens/ (shared tab screens)
│  ├─ src/lib/           supabase, auth, api (data layer), stripe, fees, format, i18n, theme, env
│  ├─ src/hooks/         TanStack Query hooks
│  ├─ src/store/         Zustand stores (session, filters, shortlist)
│  ├─ src/data/mock.ts   Demo data (used when Supabase isn't configured)
│  └─ src/types/         Domain types (mirror the database JSON)
├─ supabase/
│  ├─ migrations/        Full SQL schema: tables, relations, RLS, triggers, RPC functions
│  ├─ functions/         Edge Functions: create-payment-intent, stripe-webhook, approve-delivery
│  └─ tests/             Database tests (PGlite) for RPCs + RLS
├─ landing/              Marketing landing page (single HTML file)
└─ design/               UI design exports (PDF + screen PNGs)
```

## Quick start (demo mode — no backend needed)

Requirements: **Node 20+**, the **Expo Go** app on your phone (or an iOS Simulator / Android Emulator).

```bash
cd mobile
npm install
npx expo start
```

Scan the QR code with Expo Go. Without Supabase keys the app runs in **demo mode** with sample data:
sign in with any email and any 6‑digit code, pick *Business* or *Creator*, and explore every screen.

> **Stripe, Apple Sign In and Google Sign In need a development build** (they include native code not in Expo Go):
> `npx expo run:ios` / `npx expo run:android`, or in the cloud: `npx eas-cli@latest build --profile development`.

## Connect the real backend

1. **Create a Supabase project** at supabase.com (choose an EU region if most users are in Europe).
2. **Apply the schema**
   ```bash
   npm i -g supabase            # or: npx supabase
   supabase login
   supabase link --project-ref <your-project-ref>
   supabase db push             # runs supabase/migrations/*.sql
   ```
3. **Auth providers** (Supabase → Authentication → Providers): enable *Email* (OTP), *Apple*, *Google*.
   Add `collably://auth-callback` to *Redirect URLs*.
4. **App env** — copy and fill:
   ```bash
   cp mobile/.env.example mobile/.env
   # EXPO_PUBLIC_SUPABASE_URL, EXPO_PUBLIC_SUPABASE_ANON_KEY, EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY
   ```
5. **Stripe** (test mode): enable Connect (Express). Then:
   ```bash
   supabase secrets set STRIPE_SECRET_KEY=sk_test_... STRIPE_WEBHOOK_SECRET=whsec_...
   supabase functions deploy create-payment-intent
   supabase functions deploy approve-delivery
   supabase functions deploy stripe-webhook --no-verify-jwt
   ```
   Add a webhook endpoint in Stripe → `https://<project-ref>.functions.supabase.co/stripe-webhook`
   with events `payment_intent.succeeded`, `payment_intent.payment_failed`, `account.updated`, `charge.refunded`.
6. Restart `npx expo start` — the demo banner disappears and the app uses Supabase.

## Scripts

| Where | Command | What it does |
|---|---|---|
| `mobile/` | `npm start` | Expo dev server |
| `mobile/` | `npm run typecheck` | TypeScript (strict) |
| `mobile/` | `npx expo export --platform ios` | Production JS bundle (catches build errors) |
| `supabase/tests/` | `npm i && npm test` | Runs the migration in real Postgres (PGlite) and tests RPCs + RLS as different users |

## What's implemented

- **Auth**: email one‑time code, Sign in with Apple (iOS), Google OAuth (PKCE); session persisted; role‑based navigation guards.
- **Onboarding**: role choice, business setup, creator setup (niches, rates, barter), connect Instagram/TikTok (OAuth via Edge Function placeholder).
- **Business**: Discover (search, quick chips, filters sheet, sort), creator profile / media kit (score breakdown, stats per platform, audience, rates, reviews), shortlist, send offer (deliverables, cash/barter, deadline, brief, fee summary), deals, deal tracker (pay into escrow, approve & release), results.
- **Creator**: offers inbox, offer detail (accept with #ad confirmation, decline with reason, counter‑offer), deals, submit post link, earnings & payouts, profile with completion.
- **Shared**: inbox (notifications), settings (notifications, legal, data export/delete, sign out).
- **Database**: 25 tables, RLS on every table, money tables writable only by the service role, guard triggers (role & score can't be self‑edited), RPCs for search (distance, filters, sort), offers, counter‑offers, deals, revisions, results, earnings.

**Next up** (see `docs/08-roadmap-and-open-questions.md`): `verify-submission`, `social-connect`, `connect-link`, stats/metrics cron jobs, Creator Score job, disputes UI, push notifications, account deletion flow.

## Publishing to GitHub

```bash
# from the repository root (this folder)
git init
git add .
git commit -m "Collably: docs, Expo app, Supabase schema"
git branch -M main
gh repo create collably --private --source=. --remote=origin --push   # with GitHub CLI
# or create an empty repo on github.com, then:
# git remote add origin https://github.com/<you>/collably.git && git push -u origin main
```

`.env` files are git‑ignored — never commit keys.
