# Agent 3: Dashboard Layout + Overview Page

## Mission

Build the dashboard shell (sidebar navigation + top bar) and the Overview page with stat cards, trend chart, recent orders, and active conversations.

## Files YOU Create (your exclusive ownership)

- `apps/web/app/dashboard/layout.tsx`
- `apps/web/app/dashboard/page.tsx`
- `apps/web/components/dashboard/sidebar.tsx`
- `apps/web/components/dashboard/stat-card.tsx`

## Files you must NOT create (owned by other agents)

- Everything in `apps/web/lib/`, `apps/web/stores/` (Agent 1)
- `apps/web/app/(auth)/*` (Agent 1)
- `apps/web/app/dashboard/products/*` (Agent 4)
- `apps/web/app/dashboard/conversations/*`, `apps/web/app/dashboard/orders/*` (Agent 5)
- `apps/web/app/dashboard/analytics/*`, `apps/web/app/dashboard/delivery/*`, `apps/web/app/dashboard/settings/*` (Agent 6)
- `apps/web/app/(marketing)/*`, `apps/web/app/onboarding/*` (Agent 7)
- `apps/web/components/dashboard/product-*`, `conversation-*`, `chat-*`, `order-*` (Agents 4-6)
- `apps/web/hooks/*` (Agents 4-6)
- `supabase/*` (Agents 2, 8)

## Specification Details

### Dashboard Layout (layout.tsx)

- Sidebar navigation (collapsible) on the left
- Top bar with tenant name and notifications bell icon
- Main content area that renders child pages
- Responsive: sidebar collapses to icons on mobile

### Sidebar (sidebar.tsx)

Navigation items (Georgian labels):

- მიმოხილვა (Overview) — /dashboard — icon: LayoutDashboard
- საუბრები (Conversations) — /dashboard/conversations — icon: MessageSquare
- შეკვეთები (Orders) — /dashboard/orders — icon: ShoppingCart
- პროდუქტები (Products) — /dashboard/products — icon: Package
- ანალიტიკა (Analytics) — /dashboard/analytics — icon: BarChart3
- მიწოდება (Delivery) — /dashboard/delivery — icon: Truck
- პარამეტრები (Settings) — /dashboard/settings — icon: Settings

Features:

- Active item highlighted with primary color
- Collapsible (icons only when collapsed)
- Bottom: user avatar + logout button
- Use Lucide React icons
- Use Next.js Link for navigation with usePathname for active state

### Stat Card Component (stat-card.tsx)

Reusable card showing:

- Icon (customizable)
- Label (text)
- Value (number/string)
- Change indicator (% up/down vs previous period, green/red)

### Overview Page (page.tsx)

Server component that fetches data from Supabase.

Layout:

1. **4 stat cards row**: Today's conversations, Today's orders, Today's revenue (₾), Avg response time
2. **7-day trend line chart** (Recharts): dual line for conversations + orders over last 7 days
3. **Recent orders table**: 5 most recent orders — columns: Order #, Customer, Total, Status, Date
4. **Active conversations needing attention**: List of conversations in HUMAN_HANDOFF state — show customer name, platform, time waiting

Import types from `@/lib/types` (created by Agent 1).
Use Supabase server client from `@/lib/supabase/server` (created by Agent 1).
Use shadcn/ui components (Card, Table, Badge) from `@/components/ui/` (created by Agent 1).

### Design

- Background: var(--surface) #F8FAFC
- Cards: white background, subtle border, rounded-lg
- Text: Georgian labels, Body 14px
- Charts: use primary (#1A73E8) and accent (#00C9A7) colors
- Responsive grid: 4 cols on desktop, 2 on tablet, 1 on mobile

## Assumptions

This agent creates files that import from lib/ and components/ui/ which are created by Agent 1. The imports should use the `@/` path alias. These will resolve after Agent 1's branch is merged first.

## Completion

Verify TypeScript syntax is correct. Commit with message "feat: add dashboard layout with sidebar and overview page". Output DONE.
