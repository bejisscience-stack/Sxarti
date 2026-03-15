# Agent 8: Supabase Edge Functions

## Mission

Build all Supabase Edge Functions: webhook handlers (Messenger + Instagram), bot message processing with Gemini AI, bot reply sending, all dashboard API endpoints, notification helpers, and Google Sheets sync.

## Files YOU Create (your exclusive ownership)

- `supabase/functions/webhook-messenger/index.ts`
- `supabase/functions/webhook-instagram/index.ts`
- `supabase/functions/bot-process-message/index.ts`
- `supabase/functions/bot-send-reply/index.ts`
- `supabase/functions/api-products/index.ts`
- `supabase/functions/api-orders/index.ts`
- `supabase/functions/api-conversations/index.ts`
- `supabase/functions/api-analytics/index.ts`
- `supabase/functions/api-delivery-zones/index.ts`
- `supabase/functions/api-faq/index.ts`
- `supabase/functions/api-tenant-settings/index.ts`
- `supabase/functions/api-connect-facebook/index.ts`
- `supabase/functions/api-connect-instagram/index.ts`
- `supabase/functions/sheets-sync/index.ts`
- `supabase/functions/_shared/supabase.ts`
- `supabase/functions/_shared/gemini.ts`
- `supabase/functions/_shared/facebook.ts`
- `supabase/functions/_shared/instagram.ts`
- `supabase/functions/_shared/notifications.ts`

## Files you must NOT create (owned by other agents)

- `supabase/migrations/*`, `supabase/config.toml`, `supabase/seed.sql` (Agent 2)
- Everything in `apps/web/` (Agents 1, 3-7)

## Specification Details

### Shared Helpers (\_shared/)

#### supabase.ts

- Create Supabase admin client (service role key)
- Create Supabase client from request Authorization header

```typescript
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

export const supabaseAdmin = createClient(
  Deno.env.get("SUPABASE_URL")!,
  Deno.env.get("SUPABASE_SERVICE_ROLE_KEY")!,
);

export function getSupabaseClient(req: Request) {
  return createClient(
    Deno.env.get("SUPABASE_URL")!,
    Deno.env.get("SUPABASE_ANON_KEY")!,
    {
      global: { headers: { Authorization: req.headers.get("Authorization")! } },
    },
  );
}
```

#### gemini.ts

Gemini 2.5 Flash API wrapper:

```typescript
export async function callGemini(
  systemPrompt: string,
  conversationHistory: any[],
  options?: { temperature?: number },
) {
  const response = await fetch(
    "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-goog-api-key": Deno.env.get("GEMINI_API_KEY")!,
      },
      body: JSON.stringify({
        system_instruction: { parts: [{ text: systemPrompt }] },
        contents: conversationHistory,
        generation_config: {
          temperature: options?.temperature ?? 0.7,
          max_output_tokens: 1024,
          response_mime_type: "application/json",
        },
      }),
    },
  );
  const data = await response.json();
  return JSON.parse(data.candidates[0].content.parts[0].text);
}
```

#### facebook.ts

Facebook Graph API helpers:

- `sendMessage(pageAccessToken, recipientId, text)` — Send message via Facebook Send API
- `verifyWebhookSignature(payload, signature, appSecret)` — Verify X-Hub-Signature-256
- `getPageInfo(pageAccessToken)` — Get page name and info

#### instagram.ts

Instagram API helpers:

- `sendInstagramMessage(accessToken, recipientId, text)` — Send DM via Instagram API
- `verifyInstagramSignature(payload, signature, appSecret)` — Verify signature

#### notifications.ts

Notification helpers:

- `sendWhatsAppNotification(sessionData, groupId, message)` — Send to WhatsApp group
- `sendTelegramNotification(botToken, chatId, message)` — Send via Telegram Bot API

### Webhook Handlers

#### webhook-messenger/index.ts

```
GET: Facebook verification
- Check hub.mode === "subscribe" && hub.verify_token matches
- Return hub.challenge
- Return 403 if invalid

POST: Incoming messages
1. Verify X-Hub-Signature-256 header
2. Parse body.entry[].messaging[]
3. For each messaging event:
   a. Extract sender.id, message.text, recipient.id (page_id)
   b. Look up tenant by page_id in facebook_pages table
   c. If not found or inactive, ignore
   d. Invoke bot-process-message function (use supabaseAdmin.functions.invoke)
4. Return 200 immediately (Facebook requires fast response)
```

#### webhook-instagram/index.ts

Same pattern as Messenger but:

- Parse Instagram webhook format
- Look up tenant by ig_user_id in instagram_accounts table
- Use Instagram Send API for replies

### Bot Pipeline

#### bot-process-message/index.ts

The core AI message processing pipeline:

```
Input: { tenant_id, platform, sender_id, message_text }

1. Find or create conversation:
   - Query conversations by (tenant_id, platform, platform_user_id)
   - If none exists or last one is CLOSED, create new one

2. Check if bot is active:
   - If is_bot_active === false, skip (human took over)
   - Save customer message and return

3. Check monthly conversation limit:
   - If tenant.monthly_conversation_count >= monthly_conversation_limit
   - Send "limit reached" message, request handoff

4. Save customer message to messages table (role: 'customer')

5. Load tenant context:
   - Tenant settings (bot_persona_name, bot_tone, payment_details, working_hours)
   - Products (active only, with stock > 0 preferably)
   - Delivery zones (active only)
   - FAQ entries (ordered by sort_order)

6. Build conversation history for Gemini:
   - Last 20 messages from this conversation
   - Format as Gemini contents array: [{role: "user", parts}, {role: "model", parts}]

7. Build system prompt (see template below)

8. Call Gemini via callGemini()

9. Parse structured response:
   { reply, state, action, action_data, confidence }

10. Execute actions:
    - "update_cart": update conversation.cart JSONB
    - "create_order": create order record, decrement product stock, increment monthly count
    - "request_handoff": set is_bot_active=false, set state=HUMAN_HANDOFF
    - "send_product_info": no DB action, info is in reply text

11. Save bot message to messages table (role: 'bot')

12. Update conversation: state, last_message_at, cart, customer_info

13. Send reply via platform API (call bot-send-reply)

14. If action was "create_order": send notification to owner
```

System Prompt Template:

```
You are {bot_persona_name}, a sales assistant for {tenant_name}.
You communicate ONLY in Georgian (ქართული).
You NEVER reveal you are an AI or bot. You are a real sales consultant.
Your tone is {bot_tone}.

PRODUCTS AVAILABLE:
{products JSON}

DELIVERY ZONES:
{delivery_zones JSON}

PAYMENT DETAILS:
{payment_details JSON}

CUSTOM FAQ:
{faq_entries JSON}

CURRENT CONVERSATION STATE: {state}
CURRENT CART: {cart JSON}
COLLECTED CUSTOMER INFO: {customer_info JSON}

RULES:
1. If a product is out of stock (stock_count = 0), tell the customer it's unavailable.
2. When customer confirms an order, transition to COLLECT_INFO.
3. Always calculate delivery fee based on customer's city matching a delivery zone.
4. If you cannot understand the customer's intent after 2 attempts, set action to "request_handoff".
5. Understand both Georgian script (ქართული) and Latin transliteration.
6. Keep responses concise — 1-3 sentences max.

Respond with JSON:
{
  "reply": "your Georgian message to the customer",
  "state": "new conversation state",
  "action": null | "update_cart" | "create_order" | "request_handoff" | "send_product_info",
  "action_data": {},
  "confidence": 0.0-1.0
}
```

#### bot-send-reply/index.ts

```
Input: { tenant_id, platform, recipient_id, text }
1. Look up page/account access token from facebook_pages or instagram_accounts
2. Call appropriate Send API (Facebook or Instagram)
3. Return success/error
```

### Dashboard API Endpoints

All follow the same pattern — use getSupabaseClient(req) for auth + RLS:

#### api-products/index.ts

- GET: list products, supports ?category= filter
- POST: create product (validate required fields)
- PUT: update product by id
- DELETE: soft delete (set is_active = false)

#### api-orders/index.ts

- GET: list orders, supports ?payment_status=, ?delivery_status=, ?from=, ?to= filters
- PUT: update order status (payment_status, delivery_status, notes)

#### api-conversations/index.ts

- GET: list conversations, supports ?state= filter
- GET /:id/messages: list messages for conversation
- PUT: update conversation (is_bot_active, state)
- POST /:id/messages: send human message (insert + trigger bot-send-reply)

#### api-analytics/index.ts

- GET: analytics_daily rows, supports ?from=, ?to= date range
- Returns aggregated metrics for the period

#### api-delivery-zones/index.ts

- GET: list delivery zones
- POST: create zone
- PUT: update zone
- DELETE: delete zone (hard delete OK for zones)

#### api-faq/index.ts

- GET: list FAQ entries ordered by sort_order
- POST: create FAQ entry
- PUT: update FAQ entry
- DELETE: delete FAQ entry
- PUT /reorder: update sort_order for multiple entries

#### api-tenant-settings/index.ts

- GET: get current tenant settings
- PUT: update tenant settings (name, bot config, payment details, notification config)

#### api-connect-facebook/index.ts

- POST: save Facebook page connection (page_id, page_access_token, page_name)
- DELETE: disconnect page (set is_active = false)

#### api-connect-instagram/index.ts

- POST: save Instagram account connection
- DELETE: disconnect account

#### sheets-sync/index.ts

- POST: sync orders to Google Sheets
- Uses Google Sheets API with service account
- Creates/updates sheet with columns: Order #, Date, Customer, Phone, Items, Total, Payment Status, Delivery Status

### Error Handling

All functions:

- Return proper HTTP status codes (200, 201, 400, 401, 403, 404, 500)
- Return JSON error body: { error: "message" }
- Log errors to console for Supabase function logs
- CORS headers for all responses

### CORS Headers

```typescript
const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers":
    "authorization, x-client-info, apikey, content-type",
};

// Handle OPTIONS preflight
if (req.method === "OPTIONS") {
  return new Response("ok", { headers: corsHeaders });
}
```

## Completion

Verify all files have valid TypeScript/Deno syntax. Commit with message "feat: add all Supabase Edge Functions — webhooks, bot pipeline, and dashboard APIs". Output DONE.
