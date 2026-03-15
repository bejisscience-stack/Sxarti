# Agent 7: Landing Page + Onboarding Wizard

## Mission

Build the public marketing landing page (sxarti.ge) with all 8 sections in Georgian, and the step-by-step onboarding wizard for new businesses.

## Files YOU Create (your exclusive ownership)

- `apps/web/app/(marketing)/layout.tsx`
- `apps/web/app/(marketing)/page.tsx`
- `apps/web/components/landing/hero.tsx`
- `apps/web/components/landing/pain-points.tsx`
- `apps/web/components/landing/how-it-works.tsx`
- `apps/web/components/landing/live-demo.tsx`
- `apps/web/components/landing/features.tsx`
- `apps/web/components/landing/statistics.tsx`
- `apps/web/components/landing/pricing.tsx`
- `apps/web/components/landing/footer.tsx`
- `apps/web/app/onboarding/page.tsx`

## Files you must NOT create (owned by other agents)

- Everything in `apps/web/lib/`, `apps/web/stores/` (Agent 1)
- `apps/web/app/(auth)/*` (Agent 1)
- `apps/web/app/dashboard/*` (Agents 3-6)
- `apps/web/components/dashboard/*` (Agents 3-6)
- `apps/web/hooks/*` (Agents 4-6)
- `supabase/*` (Agents 2, 8)

## Specification Details

### LANDING PAGE (sxarti.ge)

All text in Georgian. Single page, scroll-based, 8 sections.

#### Marketing Layout (layout.tsx)

- Navbar: Sxarti logo, nav links (ფუნქციები, ფასები, კონტაქტი), "შესვლა" (Login) and "სცადე უფასოდ" (Try Free) CTA button
- Sticky navbar on scroll
- No sidebar

#### Section 1: Hero (hero.tsx)

- Headline: "სხარტი პასუხი ყველა შეტყობინებაზე" (Quick answer to every message)
- Subtext: ~2 sentences explaining the AI bot value prop for Georgian businesses
- CTA button: "სცადე უფასოდ" (Try for Free) → links to /register
- Right side: animated chat mockup showing a sample Messenger conversation in Georgian
  - Use CSS animations for typing indicator and message appear effects
  - Show realistic conversation: greeting → product question → price → order

#### Section 2: Pain Points (pain-points.tsx)

3 cards with icons and statistics:

1. ნელი პასუხი (Slow Response): "საშუალოდ 28 საათი სჭირდება ბიზნესს პასუხისთვის" — icon: Clock
2. გამოტოვებული შეტყობინებები (Missed Messages): "46% შეტყობინება რჩება უპასუხოდ სამუშაო საათების შემდეგ" — icon: MessageSquareOff
3. განმეორებადი კითხვები (Repetitive Questions): "80% კითხვა ერთი და იგივეა" — icon: RefreshCw

#### Section 3: How It Works (how-it-works.tsx)

3 steps with numbered circles and icons:

1. "დააკავშირე Facebook გვერდი" (Connect Facebook Page) — icon: Facebook
2. "დაამატე პროდუქტები" (Add Products) — icon: Package
3. "სხარტი ყიდის 24/7" (Sxarti Sells 24/7) — icon: Bot

Arrow/line connecting the steps. Each step has a brief description paragraph.

#### Section 4: Live Demo (live-demo.tsx)

- Interactive chat widget embedded in the page
- Text input where visitor can type a message in Georgian
- Simulated bot response (can be hardcoded responses or call Gemini API)
- Styled like a Messenger chat window
- Pre-filled with sample messages to show conversation flow

#### Section 5: Features (features.tsx)

6-card grid (3x2 on desktop, 2x3 tablet, 1x6 mobile):

1. AI ბოტი (AI Bot): "ქართულენოვანი AI, რომელიც ესმის და პასუხობს" — icon: Bot
2. მარაგის მართვა (Stock Management): "ავტომატური მარაგის თვალყურის დევნება" — icon: Warehouse
3. შეკვეთის ჩაწერა (Order Recording): "ყველა შეკვეთა ერთ ადგილას" — icon: ClipboardList
4. 24/7 მომსახურება (24/7 Coverage): "ღამითაც, შაბათ-კვირასაც" — icon: Clock
5. ანალიტიკა (Analytics): "გაყიდვების სტატისტიკა რეალურ დროში" — icon: BarChart
6. ადამიანის ჩართვა (Human Handoff): "რთულ კითხვებზე ავტომატური გადამისამართება" — icon: UserCheck

#### Section 6: Statistics (statistics.tsx)

Full-width banner/bar with 4 statistics:

- 21x მეტი კონვერსია (21x more conversions)
- 80% ავტომატიზირებული (80% automated)
- 24/7 მუშაობს (Works 24/7)
- <5 წამი პასუხის დრო (<5s response time)

Animated counter on scroll-into-view.

#### Section 7: Pricing (pricing.tsx)

3 pricing cards with annual/monthly toggle:

**Starter — 79₾/თვე**

- 200 საუბარი/თვეში
- 1 Facebook გვერდი
- AI ბოტი
- ძირითადი ანალიტიკა

**Business — 149₾/თვე** (highlighted/recommended)

- 1000 საუბარი/თვეში
- 3 Facebook გვერდი
- AI ბოტი + Instagram
- სრული ანალიტიკა
- Google Sheets სინქრონიზაცია

**Premium — 299₾/თვე**

- შეუზღუდავი საუბრები
- შეუზღუდავი გვერდები
- ყველა ფუნქცია
- პრიორიტეტული მხარდაჭერა

Annual toggle: 20% discount, show monthly equivalent.
Each card: CTA button "აირჩიე" (Choose) → /register

#### Section 8: Footer (footer.tsx)

- Final CTA: "მზად ხარ?" (Ready?) with "დაიწყე უფასოდ" (Start for Free) button
- Contact info: email, phone
- Social links: Facebook, Instagram
- Copyright: © 2026 Sxarti. ყველა უფლება დაცულია.

---

### ONBOARDING WIZARD (onboarding/page.tsx)

Step wizard with progress bar at top (6 steps).

#### Step 1: ბიზნესის პროფილი (Business Profile)

- Business name (required)
- Logo upload
- Contact email
- Contact phone

#### Step 2: Facebook გვერდის დაკავშირება (Connect Facebook Page)

- "Connect with Facebook" OAuth button
- After auth: show connected page name with checkmark
- Skip option

#### Step 3: პროდუქტების დამატება (Add Products)

- Minimum 1 product required
- Simplified product form: name, price (₾), stock count, image (optional)
- List of added products with remove option
- "Add Another Product" button

#### Step 4: მიწოდების ზონები (Delivery Zones)

- Pre-filled with თბილისი (Tbilisi)
- Add more zones: name, fee, estimated days
- At least 1 zone required

#### Step 5: გადახდის დეტალები (Payment Details)

- BOG IBAN field
- TBC Account field (optional)
- Payment instructions textarea

#### Step 6: ბოტის ტესტი (Test Bot)

- "Send Test Message" button
- Shows a simulated conversation preview
- Success: "თქვენი ბოტი მზადაა!" (Your bot is ready!)
- "Go to Dashboard" CTA → /dashboard

Progress bar: filled segments for completed steps, current step highlighted.
Navigation: "უკან" (Back) and "შემდეგი" (Next) buttons.
Final step: "დასრულება" (Finish) button.

### Design

- Landing page: modern, clean, lots of whitespace
- Hero: gradient background (primary to primary-dark)
- Pain point cards: white bg, shadow-md, red/warning accent colors
- Feature cards: white bg, icon in primary color circle
- Pricing: middle card elevated with "რეკომენდირებული" (Recommended) badge
- Onboarding: centered card, max-w-2xl, step indicator at top
- All animations subtle: fade-in on scroll, hover effects
- Mobile responsive throughout

## Assumptions

Imports from `@/lib/supabase/client`, `@/components/ui/*` (Agent 1).

## Completion

Verify TypeScript syntax is correct. Commit with message "feat: add landing page with all sections and onboarding wizard". Output DONE.
