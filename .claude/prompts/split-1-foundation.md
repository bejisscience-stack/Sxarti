# Agent 1: Project Foundation + Auth

## Mission

Initialize the full Next.js 14 project, install all dependencies, configure Tailwind + shadcn/ui, set up Supabase clients, TypeScript types, Zustand store, API helpers, and build the auth pages (login + register).

## Files YOU Create (your exclusive ownership)

- `package.json`
- `tsconfig.json`
- `tailwind.config.ts`
- `next.config.js`
- `postcss.config.js`
- `.env.local` (template with all env vars — no real values)
- `.gitignore`
- `apps/web/app/layout.tsx` (root layout with Inter + Noto Sans Georgian fonts)
- `apps/web/app/globals.css` (Tailwind directives + CSS custom properties for design system)
- `apps/web/lib/supabase/client.ts` (browser Supabase client)
- `apps/web/lib/supabase/server.ts` (server Supabase client)
- `apps/web/lib/supabase/middleware.ts` (auth middleware helper)
- `apps/web/lib/types.ts` (all TypeScript types matching DB schema)
- `apps/web/lib/utils.ts` (cn helper, formatCurrency for GEL, etc.)
- `apps/web/lib/api.ts` (API helper functions for Supabase Edge Functions)
- `apps/web/stores/app-store.ts` (Zustand global store)
- `apps/web/app/(auth)/layout.tsx` (centered auth layout)
- `apps/web/app/(auth)/login/page.tsx` (email login form)
- `apps/web/app/(auth)/register/page.tsx` (email register form)
- `middleware.ts` (Next.js middleware for auth redirects)
- `apps/web/components/ui/*` (shadcn/ui components — run `npx shadcn-ui@latest init`)

## Files you must NOT create (owned by other agents)

- `supabase/*` (Agent 2 and Agent 8)
- `apps/web/app/dashboard/*` (Agents 3-6)
- `apps/web/app/(marketing)/*` (Agent 7)
- `apps/web/app/onboarding/*` (Agent 7)
- `apps/web/components/dashboard/*` (Agents 3-6)
- `apps/web/components/landing/*` (Agent 7)
- `apps/web/hooks/*` (Agents 4-6)

## Specification Details

### Tech Stack

- Next.js 14 (App Router) + TypeScript
- Tailwind CSS + shadcn/ui (Radix primitives)
- Zustand + React Query (TanStack Query v5)
- Supabase JS client
- Icons: Lucide React
- Charts: Recharts (install but don't use yet)
- Fonts: Inter (Latin) + Noto Sans Georgian

### Dependencies to Install

```
next@14 react@18 react-dom@18 typescript @types/react @types/node
tailwindcss postcss autoprefixer
@supabase/supabase-js @supabase/ssr
zustand @tanstack/react-query
recharts lucide-react
clsx tailwind-merge class-variance-authority
@radix-ui/react-slot
```

### Design System (CSS Custom Properties in globals.css)

```
--primary: #1A73E8
--primary-dark: #1557B0
--accent: #00C9A7
--background: #FFFFFF
--surface: #F8FAFC
--border: #E2E8F0
--text-primary: #1A1A2E
--text-secondary: #6B7280
--danger: #EF4444
--warning: #F59E0B
--success: #10B981
```

Typography: Inter for Latin, Noto Sans Georgian for ქართული.
H1: 30px/700, H2: 24px/600, H3: 20px/600, Body: 14px/400, Small: 13px/400, Label: 12px/500

### TypeScript Types (lib/types.ts)

Generate types matching these enums and tables:

- Enums: plan_type, bot_tone, platform_type, conversation_state, message_role, payment_status, delivery_status
- Tables: tenants, facebook_pages, instagram_accounts, products, delivery_zones, conversations, messages, orders, faq_entries, analytics_daily
- Use Supabase's Database type pattern

### Zustand Store (stores/app-store.ts)

- Current tenant info
- UI state (sidebar collapsed, active conversation ID)
- Auth user reference

### Auth Pages

- Login: email + password form, "Create Account" link, Supabase Auth signInWithPassword
- Register: email + password + business name form, creates auth user + tenant record
- Layout: centered card on gradient background
- All UI text in Georgian

### Environment Variables (.env.local template)

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
FACEBOOK_VERIFY_TOKEN=
INSTAGRAM_APP_ID=
INSTAGRAM_APP_SECRET=
GEMINI_API_KEY=
GOOGLE_SERVICE_ACCOUNT_KEY=
WHATSAPP_SESSION_DATA=
TELEGRAM_BOT_TOKEN=
NEXT_PUBLIC_APP_URL=https://sxarti.ge
```

## Completion

Run `npm run build`. Commit with message "feat: initialize Next.js project with auth, Supabase clients, and design system". Output DONE when build passes.
