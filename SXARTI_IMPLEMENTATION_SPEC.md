# SXARTI — Implementation Specification

## What We're Building

Sxarti is a multi-tenant SaaS platform that automates Facebook Messenger and Instagram DM sales conversations for Georgian small businesses using AI. A business connects their Facebook page, adds their product catalog, and the AI bot handles customer conversations in Georgian 24/7 — from greeting to order confirmation.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router) + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| State | Zustand + React Query (TanStack Query) |
| Backend | Supabase Edge Functions (Deno/TypeScript) |
| Database | Supabase PostgreSQL with Row Level Security |
| Auth | Supabase Auth (email + Facebook OAuth) |
| File Storage | Supabase Storage (product images, logos) |
| Realtime | Supabase Realtime (live conversations, notifications) |
| AI Model | Google Gemini 2.5 Flash API |
| Hosting | Vercel |
| Fonts | Inter (Latin) + Noto Sans Georgian (Georgian script) via Google Fonts |

---

## Project Structure

```
sxarti/
├── apps/
│   └── web/                          # Next.js 14 App Router
│       ├── app/
│       │   ├── (marketing)/          # Public landing page
│       │   │   ├── page.tsx          # Landing page (sxarti.ge)
│       │   │   └── layout.tsx
│       │   ├── (auth)/
│       │   │   ├── login/page.tsx
│       │   │   ├── register/page.tsx
│       │   │   └── layout.tsx
│       │   ├── onboarding/
│       │   │   └── page.tsx          # Step-by-step setup wizard
│       │   ├── dashboard/
│       │   │   ├── page.tsx          # Overview
│       │   │   ├── conversations/
│       │   │   │   └── page.tsx      # Inbox with chat view
│       │   │   ├── orders/
│       │   │   │   └── page.tsx      # Order management
│       │   │   ├── products/
│       │   │   │   └── page.tsx      # Product catalog CRUD
│       │   │   ├── analytics/
│       │   │   │   └── page.tsx      # Charts and metrics
│       │   │   ├── delivery/
│       │   │   │   └── page.tsx      # Delivery zones
│       │   │   ├── settings/
│       │   │   │   └── page.tsx      # All settings tabs
│       │   │   └── layout.tsx        # Dashboard shell with sidebar
│       │   ├── layout.tsx            # Root layout
│       │   └── globals.css
│       ├── components/
│       │   ├── ui/                   # shadcn/ui components
│       │   ├── landing/              # Landing page sections
│       │   ├── dashboard/            # Dashboard-specific components
│       │   │   ├── sidebar.tsx
│       │   │   ├── stat-card.tsx
│       │   │   ├── conversation-list.tsx
│       │   │   ├── chat-thread.tsx
│       │   │   ├── order-table.tsx
│       │   │   ├── product-card.tsx
│       │   │   └── product-form.tsx
│       │   └── shared/               # Shared components
│       ├── lib/
│       │   ├── supabase/
│       │   │   ├── client.ts         # Browser Supabase client
│       │   │   ├── server.ts         # Server Supabase client
│       │   │   └── middleware.ts     # Auth middleware
│       │   ├── api.ts               # API helper functions
│       │   ├── types.ts             # TypeScript types (DB types)
│       │   └── utils.ts
│       ├── hooks/
│       │   ├── use-conversations.ts
│       │   ├── use-orders.ts
│       │   ├── use-products.ts
│       │   └── use-analytics.ts
│       └── stores/
│           └── app-store.ts          # Zustand store
├── supabase/
│   ├── migrations/                   # SQL migration files
│   │   └── 001_initial_schema.sql
│   ├── functions/                    # Edge Functions
│   │   ├── webhook-messenger/
│   │   │   └── index.ts
│   │   ├── webhook-instagram/
│   │   │   └── index.ts
│   │   ├── bot-process-message/
│   │   │   └── index.ts
│   │   ├── bot-send-reply/
│   │   │   └── index.ts
│   │   ├── api-products/
│   │   │   └── index.ts
│   │   ├── api-orders/
│   │   │   └── index.ts
│   │   ├── api-conversations/
│   │   │   └── index.ts
│   │   ├── api-analytics/
│   │   │   └── index.ts
│   │   ├── api-delivery-zones/
│   │   │   └── index.ts
│   │   ├── api-faq/
│   │   │   └── index.ts
│   │   ├── api-tenant-settings/
│   │   │   └── index.ts
│   │   ├── api-connect-facebook/
│   │   │   └── index.ts
│   │   ├── api-connect-instagram/
│   │   │   └── index.ts
│   │   ├── sheets-sync/
│   │   │   └── index.ts
│   │   └── _shared/
│   │       ├── supabase.ts           # Shared Supabase admin client
│   │       ├── gemini.ts             # Gemini API wrapper
│   │       ├── facebook.ts           # Facebook Graph API helpers
│   │       ├── instagram.ts          # Instagram API helpers
│   │       └── notifications.ts      # WhatsApp/Telegram helpers
│   ├── seed.sql                      # Test data
│   └── config.toml
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.js
└── .env.local
```

---

## Database Schema (Supabase PostgreSQL)

All tables enforce multi-tenant isolation via Row Level Security (RLS). Every query is scoped by `tenant_id`.

### Enums

```sql
CREATE TYPE plan_type AS ENUM ('starter', 'business', 'premium');
CREATE TYPE bot_tone AS ENUM ('formal', 'friendly', 'casual');
CREATE TYPE platform_type AS ENUM ('messenger', 'instagram');
CREATE TYPE conversation_state AS ENUM (
  'GREETING', 'NEEDS_ASSESSMENT', 'PRODUCT_PRESENTATION', 'UPSELL',
  'CART_REVIEW', 'COLLECT_INFO', 'DELIVERY_CALCULATION',
  'ORDER_CONFIRMATION', 'ORDER_COMPLETE', 'HUMAN_HANDOFF', 'CLOSED'
);
CREATE TYPE message_role AS ENUM ('customer', 'bot', 'human');
CREATE TYPE payment_status AS ENUM ('pending', 'confirmed', 'failed');
CREATE TYPE delivery_status AS ENUM ('pending', 'shipped', 'delivered', 'returned');
```

### Tables

#### tenants
```sql
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at TIMESTAMPTZ DEFAULT now(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE,
  owner_id UUID REFERENCES auth.users(id) NOT NULL,
  plan plan_type DEFAULT 'starter',
  plan_expires_at TIMESTAMPTZ,
  bot_persona_name TEXT DEFAULT 'გიორგი',
  bot_tone bot_tone DEFAULT 'friendly',
  working_hours_start TIME DEFAULT '09:00',
  working_hours_end TIME DEFAULT '20:00',
  payment_details JSONB DEFAULT '{}',
  -- payment_details example: {"bog_iban": "GE00BG...", "tbc_account": "...", "instructions": "..."}
  notification_config JSONB DEFAULT '{}',
  -- notification_config example: {"whatsapp_group_id": "...", "telegram_chat_id": "...", "alerts": {"new_order": true, "handoff": true, "low_stock": true}}
  google_sheets_id TEXT,
  monthly_conversation_count INTEGER DEFAULT 0,
  monthly_conversation_limit INTEGER DEFAULT 200,
  is_active BOOLEAN DEFAULT true
);
```

#### facebook_pages
```sql
CREATE TABLE facebook_pages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  page_id TEXT NOT NULL,
  page_name TEXT,
  page_access_token TEXT NOT NULL, -- encrypt with pgcrypto in production
  is_active BOOLEAN DEFAULT true,
  connected_at TIMESTAMPTZ DEFAULT now()
);
```

#### instagram_accounts
```sql
CREATE TABLE instagram_accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  ig_user_id TEXT NOT NULL,
  ig_username TEXT,
  access_token TEXT NOT NULL,
  is_active BOOLEAN DEFAULT true,
  connected_at TIMESTAMPTZ DEFAULT now()
);
```

#### products
```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  name_en TEXT,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  original_price DECIMAL(10,2),
  category TEXT,
  variants JSONB DEFAULT '[]',
  -- variants example: [{"name": "ზომა", "value": "M", "stock": 5, "price_modifier": 0}, ...]
  stock_count INTEGER DEFAULT 0,
  low_stock_threshold INTEGER DEFAULT 5,
  image_urls TEXT[] DEFAULT '{}',
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
```

#### delivery_zones
```sql
CREATE TABLE delivery_zones (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  fee DECIMAL(10,2) NOT NULL DEFAULT 0,
  estimated_days INTEGER DEFAULT 1,
  is_active BOOLEAN DEFAULT true
);
```

#### conversations
```sql
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  platform platform_type NOT NULL,
  platform_user_id TEXT NOT NULL,
  platform_user_name TEXT,
  state conversation_state DEFAULT 'GREETING',
  is_bot_active BOOLEAN DEFAULT true,
  handed_off_at TIMESTAMPTZ,
  cart JSONB DEFAULT '[]',
  -- cart example: [{"product_id": "uuid", "quantity": 2, "variant": "M"}]
  customer_info JSONB DEFAULT '{}',
  -- customer_info example: {"name": "ნინო", "phone": "+995555123456", "address": "...", "city": "თბილისი"}
  started_at TIMESTAMPTZ DEFAULT now(),
  last_message_at TIMESTAMPTZ DEFAULT now(),
  closed_at TIMESTAMPTZ
);
CREATE INDEX idx_conversations_tenant ON conversations(tenant_id);
CREATE INDEX idx_conversations_platform_user ON conversations(tenant_id, platform, platform_user_id);
```

#### messages
```sql
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE NOT NULL,
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  role message_role NOT NULL,
  content TEXT NOT NULL,
  platform_message_id TEXT,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_messages_conversation ON messages(conversation_id, created_at);
```

#### orders
```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  conversation_id UUID REFERENCES conversations(id),
  order_number TEXT UNIQUE NOT NULL,
  customer_name TEXT NOT NULL,
  customer_phone TEXT NOT NULL,
  customer_address TEXT,
  customer_city TEXT,
  items JSONB NOT NULL,
  -- items example: [{"product_id": "uuid", "name": "კამერა X1", "quantity": 1, "variant": null, "unit_price": 150.00}]
  subtotal DECIMAL(10,2) NOT NULL,
  delivery_fee DECIMAL(10,2) DEFAULT 0,
  total DECIMAL(10,2) NOT NULL,
  payment_status payment_status DEFAULT 'pending',
  delivery_status delivery_status DEFAULT 'pending',
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_orders_tenant ON orders(tenant_id, created_at DESC);
```

#### faq_entries
```sql
CREATE TABLE faq_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  question TEXT NOT NULL,
  answer TEXT NOT NULL,
  sort_order INTEGER DEFAULT 0
);
```

#### analytics_daily
```sql
CREATE TABLE analytics_daily (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE NOT NULL,
  date DATE NOT NULL,
  conversations_started INTEGER DEFAULT 0,
  conversations_completed INTEGER DEFAULT 0,
  messages_received INTEGER DEFAULT 0,
  messages_sent INTEGER DEFAULT 0,
  orders_created INTEGER DEFAULT 0,
  revenue DECIMAL(10,2) DEFAULT 0,
  avg_response_time_ms INTEGER DEFAULT 0,
  handoff_count INTEGER DEFAULT 0,
  top_products JSONB DEFAULT '[]',
  peak_hours JSONB DEFAULT '{}',
  UNIQUE(tenant_id, date)
);
```

### Row Level Security (RLS)

Apply this pattern to ALL tables (except tenants which uses owner_id):

```sql
-- Enable RLS
ALTER TABLE tenants ENABLE ROW LEVEL SECURITY;
ALTER TABLE facebook_pages ENABLE ROW LEVEL SECURITY;
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
-- ... (all tables)

-- Tenants: owner can access their own tenant
CREATE POLICY "Users can view own tenant" ON tenants
  FOR SELECT USING (owner_id = auth.uid());
CREATE POLICY "Users can update own tenant" ON tenants
  FOR UPDATE USING (owner_id = auth.uid());

-- All other tables: scoped by tenant_id
-- First create a function to get the user's tenant_id:
CREATE OR REPLACE FUNCTION get_user_tenant_id()
RETURNS UUID AS $$
  SELECT id FROM tenants WHERE owner_id = auth.uid() LIMIT 1;
$$ LANGUAGE sql SECURITY DEFINER STABLE;

-- Then apply to each table:
CREATE POLICY "Tenant isolation" ON products
  FOR ALL USING (tenant_id = get_user_tenant_id());

CREATE POLICY "Tenant isolation" ON orders
  FOR ALL USING (tenant_id = get_user_tenant_id());

-- Repeat for: facebook_pages, instagram_accounts, delivery_zones,
-- conversations, messages, faq_entries, analytics_daily
```

---

## Supabase Edge Functions

### Core Bot Pipeline: `bot-process-message`

This is the most critical function. Flow:

1. Receive message from webhook (platform, tenant_id, sender_id, text)
2. Find or create conversation record
3. Check if bot is active on this conversation (skip if human took over)
4. Check tenant's monthly conversation limit
5. Load tenant context: business profile, product catalog, delivery zones, FAQ
6. Build Gemini system prompt with all context + conversation history
7. Call Gemini 2.5 Flash API
8. Parse structured response (reply text + optional actions)
9. Execute actions: update_cart, create_order, request_handoff, etc.
10. Save bot message to messages table
11. Send reply via Facebook/Instagram Send API
12. Update conversation state and last_message_at

### Gemini API Call Format

```typescript
const response = await fetch("https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-goog-api-key": GEMINI_API_KEY,
  },
  body: JSON.stringify({
    system_instruction: {
      parts: [{ text: systemPrompt }]
    },
    contents: conversationHistory,
    generation_config: {
      temperature: 0.7,
      max_output_tokens: 1024,
      response_mime_type: "application/json", // for structured output
    },
  }),
});
```

### System Prompt Template

```
You are {bot_persona_name}, a sales assistant for {business_name}.
You communicate ONLY in Georgian (ქართული).
You NEVER reveal you are an AI or bot. You are a real sales consultant.
Your tone is {bot_tone}.

PRODUCTS AVAILABLE:
{JSON array of products with name, price, stock, description, variants}

DELIVERY ZONES:
{JSON array with zone name, fee, estimated days}

PAYMENT DETAILS:
{payment_details JSON - bank accounts, instructions}

CUSTOM FAQ:
{FAQ entries}

CURRENT CONVERSATION STATE: {state}
CURRENT CART: {cart JSON}
COLLECTED CUSTOMER INFO: {customer_info JSON}

RULES:
1. If a product is out of stock (stock_count = 0), tell the customer it's unavailable.
2. When customer confirms an order, transition to COLLECT_INFO.
3. Always calculate delivery fee based on customer's city matching a delivery zone.
4. If you cannot understand the customer's intent after 2 attempts, set action to "request_handoff".
5. Understand both Georgian script (ქართული) and Latin transliteration (e.g., "gamarjoba" = "გამარჯობა").
6. Keep responses concise — 1-3 sentences max.

Respond with JSON:
{
  "reply": "your Georgian message to the customer",
  "state": "new conversation state",
  "action": null | "update_cart" | "create_order" | "request_handoff" | "send_product_info",
  "action_data": {} // depends on action type
  "confidence": 0.0-1.0
}
```

### Webhook Handler: `webhook-messenger`

```typescript
// GET: Facebook verification
if (req.method === "GET") {
  const mode = url.searchParams.get("hub.mode");
  const token = url.searchParams.get("hub.verify_token");
  const challenge = url.searchParams.get("hub.challenge");
  if (mode === "subscribe" && token === VERIFY_TOKEN) {
    return new Response(challenge, { status: 200 });
  }
  return new Response("Forbidden", { status: 403 });
}

// POST: Incoming messages
// 1. Verify signature (X-Hub-Signature-256 header)
// 2. Parse messaging events
// 3. For each message: look up tenant by page_id, invoke bot-process-message
```

### Dashboard API Pattern

All dashboard APIs follow this pattern:

```typescript
import { createClient } from "@supabase/supabase-js";

Deno.serve(async (req) => {
  const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
    global: { headers: { Authorization: req.headers.get("Authorization")! } },
  });

  // Auth is handled by Supabase - RLS enforces tenant isolation
  if (req.method === "GET") {
    const { data, error } = await supabase
      .from("products")
      .select("*")
      .order("created_at", { ascending: false });
    return Response.json(data);
  }

  if (req.method === "POST") {
    const body = await req.json();
    const { data, error } = await supabase
      .from("products")
      .insert(body)
      .select()
      .single();
    return Response.json(data, { status: 201 });
  }
  // PUT, DELETE similarly...
});
```

---

## Frontend Pages Specification

### Design System

```
Colors:
  --primary: #1A73E8         (CTAs, links, brand)
  --primary-dark: #1557B0    (hover states)
  --accent: #00C9A7          (success, highlights)
  --background: #FFFFFF       (page bg)
  --surface: #F8FAFC          (cards, alt rows)
  --border: #E2E8F0           (dividers, inputs)
  --text-primary: #1A1A2E     (headings, body)
  --text-secondary: #6B7280   (captions, labels)
  --danger: #EF4444           (errors)
  --warning: #F59E0B          (warnings)
  --success: #10B981          (success)

Typography:
  Font: Inter (Latin) + Noto Sans Georgian (ქართული)
  H1: 30px/700  H2: 24px/600  H3: 20px/600
  Body: 14px/400  Small: 13px/400  Label: 12px/500

Components: shadcn/ui (Radix primitives + Tailwind)
Icons: Lucide React
Charts: Recharts
```

### Landing Page (sxarti.ge) — Georgian language

8 sections, single page, scroll-based:

1. **Hero**: Headline "სხარტი პასუხი ყველა შეტყობინებაზე", subtext, CTA "სცადე უფასოდ", animated chat mockup on right
2. **Pain Points**: 3 cards — slow response (28h avg), missed after-hours (46%), repetitive questions (80%)
3. **How It Works**: 3 steps — Connect Facebook → Add Products → Sxarti Sells 24/7
4. **Live Demo**: Interactive chat widget with Gemini-powered Georgian responses
5. **Features**: 6-card grid — AI Bot, Stock Management, Order Recording, 24/7 Coverage, Analytics, Human Handoff
6. **Statistics**: Banner — 21x more conversions, 80% automated, 24/7, <5s response
7. **Pricing**: 3 cards — Starter 79₾, Business 149₾ (highlighted), Premium 299₾. Annual toggle
8. **Footer**: CTA, contact, social links

### Dashboard Layout

Sidebar navigation (collapsible) + top bar with tenant name and notifications bell.

Sidebar items:
- მიმოხილვა (Overview) — /dashboard
- საუბრები (Conversations) — /dashboard/conversations
- შეკვეთები (Orders) — /dashboard/orders
- პროდუქტები (Products) — /dashboard/products
- ანალიტიკა (Analytics) — /dashboard/analytics
- მიწოდება (Delivery) — /dashboard/delivery
- პარამეტრები (Settings) — /dashboard/settings

### Page: Overview (/dashboard)

- 4 stat cards: Today's conversations, Today's orders, Today's revenue, Avg response time
- 7-day trend line chart (conversations + orders)
- Recent orders table (5 most recent)
- Active conversations requiring attention (conversations in HUMAN_HANDOFF state)

### Page: Conversations (/dashboard/conversations)

Split panel layout:
- **Left panel (40%)**: Conversation list with search, filters (All, Active, Needs Attention, Completed), each item shows customer name, last message preview, platform icon (Messenger/Instagram), state badge, timestamp
- **Right panel (60%)**: Full chat thread. Messages styled as chat bubbles (customer left, bot/human right). Text input at bottom for human takeover. "Take Over" / "Release to Bot" toggle button at top

### Page: Orders (/dashboard/orders)

- Filter bar: payment status, delivery status, date range
- Table columns: Order # (SX-XXXXX), Customer, Items (count), Total, Payment Status (badge), Delivery Status (badge), Date
- Click row to expand: full order details, update status dropdowns
- CSV export button

### Page: Products (/dashboard/products)

- Grid/List view toggle
- Each product card: image thumbnail, name, price, stock count with color indicator (green >threshold, yellow near, red below)
- "Add Product" button → modal with: name (Georgian), description, price, original price, category, variants builder, stock count, low stock threshold, image upload (drag & drop to Supabase Storage)
- Edit/delete actions on each card

### Page: Analytics (/dashboard/analytics)

- Date range picker (7d, 30d, 90d, custom)
- 4 metric cards with % change vs previous period: conversations, conversion rate, revenue, avg response time
- Line chart: conversations over time
- Bar chart: revenue over time
- Horizontal bar chart: top 5 products by order count
- Heatmap: peak messaging hours (24h x 7 days)

### Page: Settings (/dashboard/settings)

Tabs:
1. **Profile**: Business name, logo upload, contact email, phone
2. **Bot Config**: Persona name, tone (dropdown), working hours, payment details (IBAN fields)
3. **Connections**: Connected Facebook pages (with disconnect), Connected Instagram (with disconnect), "Connect New Page" button
4. **Notifications**: WhatsApp number, Telegram bot connection, toggle alerts (new order, handoff, low stock)
5. **FAQ**: Add/edit/delete custom Q&A pairs, drag to reorder
6. **Subscription**: Current plan badge, usage bar (conversations used/limit), upgrade/downgrade buttons

### Page: Onboarding (/onboarding)

Step wizard with progress bar:
1. Business Profile (name, logo, contact)
2. Connect Facebook Page (OAuth redirect)
3. Add Products (minimum 1, form with name/price/stock/image)
4. Delivery Zones (add at least Tbilisi)
5. Payment Details (BOG/TBC bank account)
6. Test Bot (send test message, see bot respond)

---

## Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Facebook
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
FACEBOOK_VERIFY_TOKEN=

# Instagram (uses same Facebook app)
INSTAGRAM_APP_ID=
INSTAGRAM_APP_SECRET=

# Gemini
GEMINI_API_KEY=

# Google Sheets
GOOGLE_SERVICE_ACCOUNT_KEY= # JSON stringified

# Notifications
WHATSAPP_SESSION_DATA=
TELEGRAM_BOT_TOKEN=

# App
NEXT_PUBLIC_APP_URL=https://sxarti.ge
```

---

## Implementation Order

### Phase 1: Foundation (start here)
1. Initialize Next.js 14 project with TypeScript, Tailwind, shadcn/ui
2. Set up Supabase project and run migration (all tables + RLS)
3. Implement Supabase Auth (email signup + login)
4. Build dashboard layout (sidebar + shell)
5. Build Products CRUD page (this tests the full Supabase flow)
6. Build basic webhook-messenger Edge Function
7. Build bot-process-message with Gemini integration
8. Test end-to-end: Facebook message → bot reply

### Phase 2: Dashboard
9. Overview page with stat cards and charts
10. Conversations page with split-panel inbox
11. Orders page with table and status management
12. Delivery zones CRUD
13. Settings page with all tabs
14. Notification system (WhatsApp/Telegram)

### Phase 3: Growth
15. Landing page (sxarti.ge)
16. Onboarding wizard
17. Google Sheets sync
18. Analytics page with charts
19. Human handoff flow
20. Instagram DM integration

---

## Key Implementation Notes

- **All UI text should support Georgian**: Use Noto Sans Georgian font. Most labels in the dashboard should be in Georgian with English as optional.
- **Supabase client**: Use `createClientComponentClient()` for client components, `createServerComponentClient()` for server components.
- **Edge Functions**: Each function is a separate directory under `supabase/functions/`. Deploy with `supabase functions deploy`.
- **RLS is critical**: Never use the service role key on the client. All client queries go through RLS.
- **Gemini responses must be JSON**: Use `response_mime_type: "application/json"` to enforce structured output.
- **Order numbers**: Generate as `SX-${nanoid(5).toUpperCase()}` for human-readable IDs.
- **Image upload**: Use Supabase Storage with a `products` bucket. Generate signed URLs for display.
- **Realtime subscriptions**: Subscribe to `conversations` and `orders` tables for live dashboard updates.
