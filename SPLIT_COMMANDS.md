# Split Execution Plan

Generated from: SXARTI_IMPLEMENTATION_SPEC.md
Date: 2026-03-15
Total agents: 8
Estimated parallel time: ~25-35 minutes (vs ~3-4 hours sequential)

## Conflict Matrix

| Agent                    | Branch                            | Files Touched                                                                                                                                                    | Safe to Run With    |
| ------------------------ | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1 — Foundation           | feat/split-1-foundation           | package.json, tsconfig, tailwind, next.config, .env, .gitignore, apps/web/app/layout.tsx, globals.css, lib/_, stores/_, (auth)/_, middleware.ts, components/ui/_ | 2, 3, 4, 5, 6, 7, 8 |
| 2 — Database             | feat/split-2-database             | supabase/config.toml, supabase/migrations/\*, supabase/seed.sql                                                                                                  | 1, 3, 4, 5, 6, 7, 8 |
| 3 — Dashboard Shell      | feat/split-3-dashboard-shell      | apps/web/app/dashboard/layout.tsx, page.tsx, components/dashboard/sidebar.tsx, stat-card.tsx                                                                     | 1, 2, 4, 5, 6, 7, 8 |
| 4 — Products             | feat/split-4-products             | apps/web/app/dashboard/products/_, components/dashboard/product-_, hooks/use-products.ts                                                                         | 1, 2, 3, 5, 6, 7, 8 |
| 5 — Conversations+Orders | feat/split-5-conversations-orders | apps/web/app/dashboard/conversations/_, orders/_, components/dashboard/conversation-_, chat-_, order-\*, hooks/use-conversations.ts, use-orders.ts               | 1, 2, 3, 4, 6, 7, 8 |
| 6 — Analytics+Settings   | feat/split-6-analytics-settings   | apps/web/app/dashboard/analytics/_, delivery/_, settings/\*, hooks/use-analytics.ts                                                                              | 1, 2, 3, 4, 5, 7, 8 |
| 7 — Landing+Onboarding   | feat/split-7-landing-onboarding   | apps/web/app/(marketing)/_, components/landing/_, app/onboarding/\*                                                                                              | 1, 2, 3, 4, 5, 6, 8 |
| 8 — Edge Functions       | feat/split-8-edge-functions       | supabase/functions/\*\* (all 19 function files + 5 shared helpers)                                                                                               | 1, 2, 3, 4, 5, 6, 7 |

**Zero file conflicts across all 8 agents.**

---

## Step 1: Create branches

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout main

# Create all 8 branches from main
git branch feat/split-1-foundation
git branch feat/split-2-database
git branch feat/split-3-dashboard-shell
git branch feat/split-4-products
git branch feat/split-5-conversations-orders
git branch feat/split-6-analytics-settings
git branch feat/split-7-landing-onboarding
git branch feat/split-8-edge-functions
```

---

## Step 2: Run agents (8 terminal tabs)

### Tab 1 — Foundation (Agent 1)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-1-foundation
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-1-foundation.md and execute all instructions.
```

### Tab 2 — Database (Agent 2)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-2-database
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-2-database.md and execute all instructions.
```

### Tab 3 — Dashboard Shell (Agent 3)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-3-dashboard-shell
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-3-dashboard-shell.md and execute all instructions.
```

### Tab 4 — Products (Agent 4)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-4-products
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-4-products.md and execute all instructions.
```

### Tab 5 — Conversations + Orders (Agent 5)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-5-conversations-orders
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-5-conversations-orders.md and execute all instructions.
```

### Tab 6 — Analytics + Settings (Agent 6)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-6-analytics-settings
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-6-analytics-settings.md and execute all instructions.
```

### Tab 7 — Landing + Onboarding (Agent 7)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-7-landing-onboarding
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-7-landing-onboarding.md and execute all instructions.
```

### Tab 8 — Edge Functions (Agent 8)

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout feat/split-8-edge-functions
claude
```

Paste inside Claude Code:

```
Read .claude/prompts/split-8-edge-functions.md and execute all instructions.
```

---

## Step 3: Merge after ALL agents finish

**Merge order: Agent 1 (foundation) FIRST, then all others (smallest to largest).**

```bash
cd /Users/bezhomatiashvili/Desktop/Sxarti
git checkout main

# 1. Foundation MUST merge first (other branches depend on its files)
git merge feat/split-1-foundation --no-ff -m "merge: split-1 foundation"

# 2. Database (3 files — smallest)
git merge feat/split-2-database --no-ff -m "merge: split-2 database schema"

# 3. Dashboard shell (4 files)
git merge feat/split-3-dashboard-shell --no-ff -m "merge: split-3 dashboard shell"

# 4. Products (4 files)
git merge feat/split-4-products --no-ff -m "merge: split-4 products page"

# 5. Analytics + Settings (4 files)
git merge feat/split-6-analytics-settings --no-ff -m "merge: split-6 analytics and settings"

# 6. Conversations + Orders (7 files)
git merge feat/split-5-conversations-orders --no-ff -m "merge: split-5 conversations and orders"

# 7. Landing + Onboarding (11 files)
git merge feat/split-7-landing-onboarding --no-ff -m "merge: split-7 landing and onboarding"

# 8. Edge Functions (19 files — largest)
git merge feat/split-8-edge-functions --no-ff -m "merge: split-8 edge functions"

# Verify build
npm run build
```

---

## Step 4: Cleanup

```bash
git branch -d feat/split-1-foundation
git branch -d feat/split-2-database
git branch -d feat/split-3-dashboard-shell
git branch -d feat/split-4-products
git branch -d feat/split-5-conversations-orders
git branch -d feat/split-6-analytics-settings
git branch -d feat/split-7-landing-onboarding
git branch -d feat/split-8-edge-functions
```

---

## Deferred Items

| Item                                   | Reason                                                                               |
| -------------------------------------- | ------------------------------------------------------------------------------------ |
| End-to-end Facebook test (spec step 8) | Requires live Facebook app credentials, webhook URL, and approved Facebook app       |
| Instagram API testing (spec step 20)   | Requires Instagram Business API approval and credentials                             |
| Google Sheets sync testing             | Requires Google service account JSON key                                             |
| Supabase Realtime testing              | Requires running Supabase instance with realtime enabled                             |
| Live Gemini API testing                | Requires GEMINI_API_KEY — bot pipeline code is written but untested against live API |
| Vercel deployment setup                | Requires Vercel account connection and environment variable configuration            |
