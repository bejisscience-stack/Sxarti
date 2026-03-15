# Agent 2: Database Schema + Seed Data

## Mission

Create the complete Supabase PostgreSQL schema with all tables, enums, indexes, Row Level Security policies, and seed data for development testing.

## Files YOU Create (your exclusive ownership)

- `supabase/config.toml`
- `supabase/migrations/001_initial_schema.sql`
- `supabase/seed.sql`

## Files you must NOT create (owned by other agents)

- Everything in `apps/web/` (Agents 1, 3-7)
- `supabase/functions/*` (Agent 8)
- `package.json`, config files (Agent 1)

## Specification Details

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

### Tables (create in this order for FK references)

1. **tenants** — id, created_at, name, slug (UNIQUE), owner_id (FK auth.users), plan (plan_type default 'starter'), plan_expires_at, bot_persona_name (default 'გიორგი'), bot_tone (default 'friendly'), working_hours_start (TIME default '09:00'), working_hours_end (TIME default '20:00'), payment_details (JSONB), notification_config (JSONB), google_sheets_id, monthly_conversation_count (default 0), monthly_conversation_limit (default 200), is_active (default true)

2. **facebook_pages** — id, tenant_id (FK tenants CASCADE), page_id, page_name, page_access_token, is_active, connected_at

3. **instagram_accounts** — id, tenant_id (FK tenants CASCADE), ig_user_id, ig_username, access_token, is_active, connected_at

4. **products** — id, tenant_id (FK tenants CASCADE), name, name_en, description, price (DECIMAL 10,2), original_price (DECIMAL 10,2), category, variants (JSONB default '[]'), stock_count (default 0), low_stock_threshold (default 5), image_urls (TEXT[] default '{}'), is_active (default true), created_at, updated_at

5. **delivery_zones** — id, tenant_id (FK tenants CASCADE), name, fee (DECIMAL 10,2 default 0), estimated_days (default 1), is_active (default true)

6. **conversations** — id, tenant_id (FK tenants CASCADE), platform (platform_type), platform_user_id, platform_user_name, state (conversation_state default 'GREETING'), is_bot_active (default true), handed_off_at, cart (JSONB default '[]'), customer_info (JSONB default '{}'), started_at, last_message_at, closed_at

7. **messages** — id, conversation_id (FK conversations CASCADE), tenant_id (FK tenants CASCADE), role (message_role), content, platform_message_id, metadata (JSONB default '{}'), created_at

8. **orders** — id, tenant_id (FK tenants CASCADE), conversation_id (FK conversations), order_number (TEXT UNIQUE), customer_name, customer_phone, customer_address, customer_city, items (JSONB), subtotal (DECIMAL 10,2), delivery_fee (DECIMAL 10,2 default 0), total (DECIMAL 10,2), payment_status (default 'pending'), delivery_status (default 'pending'), notes, created_at, updated_at

9. **faq_entries** — id, tenant_id (FK tenants CASCADE), question, answer, sort_order (default 0)

10. **analytics_daily** — id, tenant_id (FK tenants CASCADE), date (DATE), conversations_started (default 0), conversations_completed (default 0), messages_received (default 0), messages_sent (default 0), orders_created (default 0), revenue (DECIMAL 10,2 default 0), avg_response_time_ms (default 0), handoff_count (default 0), top_products (JSONB default '[]'), peak_hours (JSONB default '{}'), UNIQUE(tenant_id, date)

### Indexes

```sql
CREATE INDEX idx_conversations_tenant ON conversations(tenant_id);
CREATE INDEX idx_conversations_platform_user ON conversations(tenant_id, platform, platform_user_id);
CREATE INDEX idx_messages_conversation ON messages(conversation_id, created_at);
CREATE INDEX idx_orders_tenant ON orders(tenant_id, created_at DESC);
```

### Row Level Security

Enable RLS on ALL tables. Create helper function:

```sql
CREATE OR REPLACE FUNCTION get_user_tenant_id()
RETURNS UUID AS $$
  SELECT id FROM tenants WHERE owner_id = auth.uid() LIMIT 1;
$$ LANGUAGE sql SECURITY DEFINER STABLE;
```

Policies:

- tenants: SELECT/UPDATE WHERE owner_id = auth.uid(). INSERT allowed for authenticated users.
- All other tables: FOR ALL USING (tenant_id = get_user_tenant_id()) WITH CHECK (tenant_id = get_user_tenant_id())

Also create a service role bypass for Edge Functions:

```sql
-- Service role can access all data (for Edge Functions)
-- This is handled by Supabase automatically when using service_role key
```

### Seed Data (seed.sql)

Create test data for development:

- 1 test tenant (name: "ტესტ მაღაზია", slug: "test-shop", plan: 'business')
- 5 sample products (Georgian names, realistic prices in GEL)
- 3 delivery zones (თბილისი 5₾, ბათუმი 10₾, რეგიონები 15₾)
- 3 FAQ entries in Georgian
- 5 sample conversations in various states
- 10 sample messages
- 3 sample orders
- 7 days of analytics_daily data

### config.toml

Standard Supabase config with:

- project_id matching your setup
- API port 54321
- DB port 54322
- Studio port 54323

## Completion

Verify SQL syntax is valid (no syntax errors). Commit with message "feat: add complete database schema with RLS, indexes, and seed data". Output DONE.
