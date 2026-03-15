# Agent 6: Analytics + Delivery + Settings Pages

## Mission

Build the Analytics dashboard (charts + metrics), Delivery zones CRUD page, and Settings page with all tabs.

## Files YOU Create (your exclusive ownership)

- `apps/web/app/dashboard/analytics/page.tsx`
- `apps/web/app/dashboard/delivery/page.tsx`
- `apps/web/app/dashboard/settings/page.tsx`
- `apps/web/hooks/use-analytics.ts`

## Files you must NOT create (owned by other agents)

- Everything in `apps/web/lib/`, `apps/web/stores/` (Agent 1)
- `apps/web/app/dashboard/layout.tsx`, `page.tsx` (Agent 3)
- `apps/web/components/dashboard/sidebar.tsx`, `stat-card.tsx` (Agent 3)
- `apps/web/app/dashboard/products/*` (Agent 4)
- `apps/web/app/dashboard/conversations/*`, `orders/*` (Agent 5)
- `apps/web/hooks/use-products.ts`, `use-conversations.ts`, `use-orders.ts` (Agents 4, 5)
- `supabase/*` (Agents 2, 8)

## Specification Details

### ANALYTICS PAGE (analytics/page.tsx)

#### Date Range Controls

- Preset buttons: 7 დღე (7d), 30 დღე (30d), 90 დღე (90d), custom date range picker
- Period comparison: show % change vs previous equivalent period

#### Metric Cards (top row, 4 cards)

With % change indicator vs previous period:

1. საუბრები (Conversations) — total conversations_started
2. კონვერსია (Conversion Rate) — orders_created / conversations_started \* 100
3. შემოსავალი (Revenue) — sum of revenue, in ₾
4. საშუალო პასუხის დრო (Avg Response Time) — avg_response_time_ms formatted

#### Charts (Recharts)

1. **Line chart**: Conversations over time (conversations_started per day)
2. **Bar chart**: Revenue over time (revenue per day, in ₾)
3. **Horizontal bar chart**: Top 5 products by order count (from top_products JSONB)
4. **Heatmap**: Peak messaging hours — 24h (x-axis) × 7 days (y-axis), color intensity by message count. Use peak_hours data from analytics_daily.

Chart colors: primary (#1A73E8), accent (#00C9A7), secondary colors for multi-series.

#### Analytics Hook (use-analytics.ts)

```typescript
// useAnalytics(dateRange) — fetch analytics_daily rows for period
// useAnalyticsComparison(dateRange) — current vs previous period metrics
```

---

### DELIVERY PAGE (delivery/page.tsx)

#### Layout

- Header: "მიწოდების ზონები" (Delivery Zones) with "ზონის დამატება" (Add Zone) button
- Table of existing zones:
  - Zone name
  - Fee (₾)
  - Estimated days
  - Active toggle
  - Edit/Delete actions
- Add/Edit form (inline or modal):
  - Name (required)
  - Fee in ₾ (required, min 0)
  - Estimated delivery days (required, min 1)
  - is_active toggle

Use Supabase client directly (simple CRUD, no dedicated hook needed since it's a small page).

---

### SETTINGS PAGE (settings/page.tsx)

Tab-based layout using shadcn/ui Tabs component.

#### Tab 1: პროფილი (Profile)

- Business name (text input, maps to tenants.name)
- Logo upload (Supabase Storage)
- Contact email
- Contact phone
- Save button

#### Tab 2: ბოტის კონფიგურაცია (Bot Config)

- Persona name (default "გიორგი") — maps to bot_persona_name
- Tone dropdown: ფორმალური (formal), მეგობრული (friendly), თავისუფალი (casual)
- Working hours: start time picker, end time picker
- Payment details:
  - BOG IBAN field
  - TBC Account field
  - Payment instructions textarea
  - (stored as JSONB in tenants.payment_details)
- Save button

#### Tab 3: კავშირები (Connections)

- Connected Facebook Pages section:
  - List of connected pages with page name, status, disconnect button
  - "Connect New Page" button → Facebook OAuth redirect
- Connected Instagram section:
  - Same pattern
  - "Connect Instagram" button

#### Tab 4: შეტყობინებები (Notifications)

- WhatsApp notification number input
- Telegram bot connection:
  - Telegram chat ID input
  - Test notification button
- Alert toggles (each a switch):
  - ახალი შეკვეთა (New order)
  - ადამიანის ჩართვა (Handoff)
  - მარაგი ამოიწურება (Low stock)
- Save button (stores as JSONB in tenants.notification_config)

#### Tab 5: ხშირად დასმული კითხვები (FAQ)

- List of Q&A pairs
- Each pair: question text, answer text, drag handle for reorder
- Add new pair button
- Edit inline
- Delete with confirmation
- Drag to reorder (updates sort_order)

#### Tab 6: გამოწერა (Subscription)

- Current plan badge (starter/business/premium)
- Usage bar: conversations used / limit (monthly_conversation_count / monthly_conversation_limit)
- Plan comparison cards:
  - Starter 79₾/თვე: up to 200 conversations, 1 page
  - Business 149₾/თვე: up to 1000 conversations, 3 pages (highlighted as recommended)
  - Premium 299₾/თვე: unlimited conversations, unlimited pages
- Annual toggle: show 20% discount
- Upgrade/Downgrade buttons (update tenants.plan)

### Design

- Analytics charts: consistent color palette, responsive containers
- Delivery table: simple, clean, same style as orders table
- Settings tabs: vertical tabs on desktop, horizontal on mobile
- All text in Georgian
- Form inputs: shadcn/ui Input, Select, Switch, Textarea
- Currency always shown as ₾

## Assumptions

Imports from `@/lib/types`, `@/lib/supabase/client`, `@/components/ui/*` (Agent 1).

## Completion

Verify TypeScript syntax is correct. Commit with message "feat: add analytics dashboard, delivery zones, and settings pages". Output DONE.
