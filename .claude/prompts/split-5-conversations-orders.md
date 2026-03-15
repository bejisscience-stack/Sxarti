# Agent 5: Conversations + Orders Pages

## Mission

Build the Conversations inbox (split-panel with chat thread and human handoff) and the Orders management page (table with filters, status updates, CSV export).

## Files YOU Create (your exclusive ownership)

- `apps/web/app/dashboard/conversations/page.tsx`
- `apps/web/components/dashboard/conversation-list.tsx`
- `apps/web/components/dashboard/chat-thread.tsx`
- `apps/web/hooks/use-conversations.ts`
- `apps/web/app/dashboard/orders/page.tsx`
- `apps/web/components/dashboard/order-table.tsx`
- `apps/web/hooks/use-orders.ts`

## Files you must NOT create (owned by other agents)

- Everything in `apps/web/lib/`, `apps/web/stores/` (Agent 1)
- `apps/web/app/dashboard/layout.tsx`, `page.tsx` (Agent 3)
- `apps/web/components/dashboard/sidebar.tsx`, `stat-card.tsx` (Agent 3)
- `apps/web/app/dashboard/products/*` (Agent 4)
- `apps/web/hooks/use-products.ts` (Agent 4)
- `apps/web/app/dashboard/analytics/*`, `delivery/*`, `settings/*` (Agent 6)
- `apps/web/hooks/use-analytics.ts` (Agent 6)
- `supabase/*` (Agents 2, 8)

## Specification Details

### CONVERSATIONS PAGE

#### Layout (page.tsx)

Split panel layout:

- **Left panel (40% width)**: Conversation list
- **Right panel (60% width)**: Chat thread
- On mobile: full-width list, click to navigate to thread

#### Conversation List (conversation-list.tsx)

- Search bar (filter by customer name)
- Filter tabs: ყველა (All), აქტიური (Active), ყურადღება (Needs Attention), დასრულებული (Completed)
  - Active: state not in (CLOSED, ORDER_COMPLETE)
  - Needs Attention: state = HUMAN_HANDOFF
  - Completed: state in (CLOSED, ORDER_COMPLETE)
- Each list item shows:
  - Customer name (platform_user_name)
  - Last message preview (truncated to ~50 chars)
  - Platform icon: Messenger (blue) or Instagram (gradient)
  - State badge (colored): e.g., "მოლოდინი" (waiting), "შეკვეთა" (ordering), etc.
  - Timestamp (relative: "2 წუთის წინ", "1 საათის წინ")
  - Unread indicator dot
- Selected item highlighted
- Sorted by last_message_at DESC

#### Chat Thread (chat-thread.tsx)

- Header: customer name, platform icon, state badge, "Take Over" / "Release to Bot" toggle button
- Message bubbles:
  - Customer messages: left-aligned, gray background
  - Bot messages: right-aligned, primary color background, white text
  - Human messages: right-aligned, accent color background, "ადამიანი" (human) label
  - Each bubble: content text, timestamp below, role indicator
- Auto-scroll to bottom on new messages
- Text input at bottom for human takeover:
  - Textarea with send button
  - Disabled when bot is active (is_bot_active = true)
  - Placeholder: "აკრიფეთ შეტყობინება..." (Type a message...)
- Supabase Realtime subscription for live message updates

#### Human Handoff Flow

- "Take Over" button: sets is_bot_active = false, sets handed_off_at = now()
- "Release to Bot" button: sets is_bot_active = true
- When human types and sends:
  - Insert message with role='human'
  - Call bot-send-reply Edge Function to send via Facebook/Instagram API

#### Conversations Hook (use-conversations.ts)

```typescript
// useConversations(filter?) — list conversations with optional filter
// useConversation(id) — single conversation with messages
// useConversationMessages(conversationId) — messages for a conversation
// useSendHumanMessage() — mutation to send as human
// useToggleBotActive() — mutation to toggle bot on/off
// useRealtimeMessages(conversationId) — Supabase realtime subscription
```

---

### ORDERS PAGE

#### Layout (page.tsx)

- Header: "შეკვეთები" (Orders) with CSV export button
- Filter bar:
  - Payment status dropdown: ყველა (All), მომლოდინე (Pending), დადასტურებული (Confirmed), უარყოფილი (Failed)
  - Delivery status dropdown: ყველა (All), მომლოდინე (Pending), გაგზავნილი (Shipped), ჩაბარებული (Delivered), დაბრუნებული (Returned)
  - Date range picker (from/to)
- Order count display

#### Order Table (order-table.tsx)

Table columns:

- Order # (SX-XXXXX format)
- Customer name
- Items count (from items JSONB array length)
- Total (₾)
- Payment Status: badge with colors — pending(yellow), confirmed(green), failed(red)
- Delivery Status: badge — pending(gray), shipped(blue), delivered(green), returned(red)
- Date (formatted Georgian date)

Row click → expand to show:

- Full order details: all items with names, quantities, unit prices
- Customer info: name, phone, address, city
- Status update dropdowns: change payment_status and delivery_status
- Notes textarea
- Link to conversation (if conversation_id exists)

#### CSV Export

- Button exports current filtered view as CSV
- Columns: order_number, customer_name, customer_phone, customer_address, items (joined), total, payment_status, delivery_status, created_at
- Filename: `sxarti-orders-{date}.csv`

#### Orders Hook (use-orders.ts)

```typescript
// useOrders(filters?) — list orders with optional filters
// useOrder(id) — single order details
// useUpdateOrderStatus() — mutation to update payment/delivery status
// useExportOrders() — generate CSV from current data
```

### Design

- Conversation list: border-r divider, hover:bg-surface
- Chat bubbles: max-w-[70%], rounded-2xl, px-4 py-2
- Order table: striped rows, hover highlight, sticky header
- Status badges: rounded-full, px-3 py-1, text-xs font-medium
- All text in Georgian

## Assumptions

Imports from `@/lib/types`, `@/lib/supabase/client`, `@/components/ui/*` (Agent 1).

## Completion

Verify TypeScript syntax is correct. Commit with message "feat: add conversations inbox with human handoff and orders management page". Output DONE.
