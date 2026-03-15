# Agent 4: Products Page

## Mission

Build the Products CRUD page with grid/list view, product cards, add/edit product form modal with image upload, and the React Query hook for products data.

## Files YOU Create (your exclusive ownership)

- `apps/web/app/dashboard/products/page.tsx`
- `apps/web/components/dashboard/product-card.tsx`
- `apps/web/components/dashboard/product-form.tsx`
- `apps/web/hooks/use-products.ts`

## Files you must NOT create (owned by other agents)

- Everything in `apps/web/lib/`, `apps/web/stores/` (Agent 1)
- `apps/web/app/dashboard/layout.tsx`, `apps/web/app/dashboard/page.tsx` (Agent 3)
- `apps/web/components/dashboard/sidebar.tsx`, `stat-card.tsx` (Agent 3)
- `apps/web/app/dashboard/conversations/*`, `orders/*` (Agent 5)
- `apps/web/app/dashboard/analytics/*`, `delivery/*`, `settings/*` (Agent 6)
- `apps/web/hooks/use-conversations.ts`, `use-orders.ts`, `use-analytics.ts` (Agents 5, 6)
- `supabase/*` (Agents 2, 8)

## Specification Details

### Products Page (page.tsx)

- Header: "პროდუქტები" (Products) with "პროდუქტის დამატება" (Add Product) button
- Grid/List view toggle (default: grid)
- Search bar to filter products by name
- Category filter dropdown
- Product count display

### Product Card (product-card.tsx)

Grid view card showing:

- Image thumbnail (first from image_urls array, placeholder if none)
- Product name (Georgian)
- Price in ₾ (show original_price with strikethrough if different)
- Stock count with color indicator:
  - Green: stock > low_stock_threshold
  - Yellow: stock <= low_stock_threshold but > 0
  - Red: stock = 0 (out of stock badge)
- Category badge
- Active/inactive toggle
- Edit button (pencil icon) → opens product-form modal
- Delete button (trash icon) → confirmation dialog

List view: same data in a table row format.

### Product Form (product-form.tsx)

Modal dialog (shadcn/ui Dialog) for add/edit:

- **name** (required): Georgian product name text input
- **name_en** (optional): English name
- **description**: Textarea
- **price** (required): Number input with ₾ symbol
- **original_price**: Number input (shown as strikethrough if set)
- **category**: Text input with autocomplete from existing categories
- **variants**: Dynamic builder
  - Add variant button
  - Each variant row: name (e.g., "ზომა"), value (e.g., "M"), stock count, price modifier (±)
  - Remove variant button
- **stock_count** (required): Number input
- **low_stock_threshold**: Number input (default 5)
- **image_urls**: Drag & drop image upload area
  - Upload to Supabase Storage `products` bucket
  - Show preview thumbnails
  - Reorder by drag
  - Remove image button
- **is_active**: Toggle switch

Form validation:

- Name required, min 2 chars
- Price required, must be > 0
- Stock count required, must be >= 0
- Show validation errors inline

Submit: POST for new, PUT for edit. Use the use-products hook.

### Products Hook (use-products.ts)

React Query (TanStack Query) hook:

```typescript
// useProducts() — list all products for current tenant
// useProduct(id) — get single product
// useCreateProduct() — mutation to create
// useUpdateProduct() — mutation to update
// useDeleteProduct() — mutation to delete
```

Use Supabase client from `@/lib/supabase/client`.
Invalidate queries on mutations.
Type with Product type from `@/lib/types`.

### Design

- Cards: white bg, rounded-xl, shadow-sm, hover:shadow-md transition
- Image area: aspect-square, rounded-lg, object-cover
- Price: text-lg font-bold, original price in text-sm text-secondary line-through
- Stock badge: px-2 py-0.5 rounded-full text-xs
- Modal: max-w-2xl, scrollable form body
- All text labels in Georgian

## Assumptions

Imports from `@/lib/types`, `@/lib/supabase/client`, `@/components/ui/*` (Agent 1).
Uses dashboard layout from Agent 3.

## Completion

Verify TypeScript syntax is correct. Commit with message "feat: add products page with CRUD, grid/list view, and image upload". Output DONE.
