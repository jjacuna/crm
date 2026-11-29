# AI CRM — Product Requirements Document
## "Mini Go High Level" for Small Businesses

### Overview

Build an AI-powered CRM with a built-in landing page, lead capture, email follow-up, and sales pipeline. When deployed to Railway, the root URL is your business website and `/dashboard` is your private CRM. One app, one URL, everything a small business needs.

**Tech Stack:** Node.js + Express + SQLite (better-sqlite3) + Vanilla HTML/CSS/JS
**AI Brain:** OpenRouter API (openrouter-kit npm package)
**Email:** Resend API (resend npm package — 100 free emails/day)
**SMS:** Twilio API (twilio npm package — $0.0079/message)
**Charts:** Chart.js (CDN, no install needed)
**Hosting:** Railway ($5/month)

### Brand Design (Black & Gold Theme)
```
Background:        #0A0A0A (near black)
Card/Panel BG:     #111111 (dark gray cards)
Border/Divider:    #222222 (subtle borders)
Primary Accent:    #D4AF37 (gold — buttons, highlights, active states, pipeline headers)
Gold Light:        #E8C85A (hover states, gradients)
Gold Glow:         rgba(212,175,55,0.15) (subtle glows behind cards)
Text Primary:      #F5F5F5 (white text)
Text Muted:        #A0A0A0 (gray secondary text)
Success:           #22C55E (won deals, completed tasks)
Danger:            #EF4444 (lost deals, errors, overdue)
```

**Design Reference:** Dark background, gold accent cards with subtle gold borders, Kanban columns with gold headers (Leads → Qualified → Negotiation → Closed), contacts sidebar on the left, AI chatbot panel on the right with gold send button. Clean, minimal, impressive. See attached mockup image.

### NPM Packages
```json
{
  "dependencies": {
    "express": "^5.2",
    "better-sqlite3": "^11.0",
    "openrouter-kit": "^1.0",
    "resend": "^4.0",
    "twilio": "^5.0",
    "dotenv": "^16.0",
    "uuid": "^10.0"
  }
}
```

### Research — Existing Tools to Accelerate Build
- **better-sqlite3** — Fastest SQLite driver for Node.js, synchronous API (no async complexity for beginners)
- **resend** — Official Resend SDK. 3 lines to send an email. Free tier: 100 emails/day, 3,000/month
- **twilio** — Official Twilio SDK. 5 lines to send an SMS. Free trial: $15.50 credit
- **openrouter-kit** — Simplified OpenRouter client (already used in current CRM MVP)
- **Chart.js** — Load via CDN (`<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>`), no build step
- **Stripe Checkout Links** — No SDK needed. Student creates a Payment Link in Stripe dashboard, pastes URL in .env. Stripe handles everything.

---

## Architecture

```
yourapp.up.railway.app/              → Public landing page (your website)
yourapp.up.railway.app/dashboard     → Private CRM dashboard
yourapp.up.railway.app/api/          → REST API endpoints
```

The landing page IS part of the CRM. Leads captured on the landing page flow directly into the CRM contacts table. No separate website needed.

---

## Build Phases

### PHASE 1: Core CRM (Build During Workshop)

**Contacts**
- Fields: name, email, phone, company, status, lead_source, created_at
- Status options: Lead, Customer, VIP, Inactive
- Lead source options: Website Form, TikTok, Referral, Workshop, Cold Outreach, Other
- Full CRUD (create, read, update, delete)
- Search bar with real-time filtering by name, email, or company

**Opportunities / Deals**
- Fields: title, contact_id, value, stage, expected_close_date, created_at
- Stage options: New Lead → Contacted → Proposal → Negotiation → Won → Lost
- Kanban-style board view (drag cards between columns)
- List view option (table with sorting)
- Link deals to contacts

**AI Chat Assistant**
- Floating chat widget in bottom-right corner of dashboard
- Natural language commands:
  - "Add a contact named Maria Garcia, email maria@example.com, from TikTok"
  - "Show me all leads from this week"
  - "Create a deal for Maria, $5,000, proposal stage"
  - "How many deals did I close this month?"
- Uses OpenRouter API with system prompt for CRM context
- Returns confirmations and can query data

**Dashboard Home**
- Total contacts count
- Total pipeline value (sum of open deals)
- Deals won this month (count + value)
- Deals lost this month
- Recent activity feed (last 10 actions)
- Top 5 deals by value

**Branding**
- Student customizes: business name, logo, primary color, accent color
- Colors stored in a simple config or .env variables
- Applied consistently across landing page and dashboard
- Dark theme by default with customizable accent

---

### PHASE 2: Two Public Pages — Lead Magnet + Sales (Build During Workshop)

Every business needs exactly two pages. That's it.

**Page 1: Lead Magnet Page (root URL `/`)**
- Headline + subheadline describing the free offer (guide, checklist, video, etc.)
- Simple form: Name + Email only (keep it minimal)
- Submit button with clear CTA ("Get the Free Guide")
- Form submission:
  - Creates a contact in CRM with status "Lead" and lead_source "Website Form"
  - Sends welcome email via Resend with the lead magnet link (if email is set up)
  - Redirects to a thank you message
- Clean, modern, single-column design
- Student's brand colors applied
- Mobile responsive

**Page 2: Sales Page (`/offer`)**
- Headline about the paid product/service
- Benefits list (3-5 bullet points)
- Price and what's included
- CTA button that redirects to an external Stripe Checkout link
- No embedded Stripe — just a link: `https://buy.stripe.com/xxxxx`
- Student sets up Stripe Checkout separately and pastes the link in .env

**Why just a redirect to Stripe?**
Embedding Stripe requires backend payment processing, webhooks, and PCI compliance. A Stripe Checkout link handles all of that for you — Stripe hosts the payment page, collects the money, and you get paid. Simple. Students can upgrade to embedded checkout later.

**Products / Services (for CRM tracking)**
- Fields: name, description, price, category, is_active
- Products display on the sales page
- Link products to contacts (purchased / interested)

**Config:**
```env
STRIPE_CHECKOUT_URL=https://buy.stripe.com/your-link-here
LEAD_MAGNET_URL=https://drive.google.com/your-free-guide
```

---

### PHASE 3: SaaS Metrics Dashboard (Post-Workshop, 1-2 hours)

**Metrics Page (/dashboard/metrics)**
- **MRR (Monthly Recurring Revenue)** — sum of active subscriptions or recurring deal values
- **ARR (Annual Recurring Revenue)** — MRR x 12
- **Total Revenue** — sum of all won deals
- **CAC (Customer Acquisition Cost)** — total marketing spend / new customers this month (manual input for spend)
- **LTV (Customer Lifetime Value)** — average revenue per customer x average customer lifespan
- **Conversion Rate** — leads converted to customers / total leads
- **Pipeline Value** — sum of all open deals
- **Deals by Stage** — bar chart showing count per stage
- **Revenue by Month** — line chart (last 6 months)
- **Lead Source Breakdown** — pie chart showing where leads come from

**Implementation Notes:**
- Charts: use Chart.js (CDN, no build step)
- Calculate metrics server-side from SQLite queries
- Endpoint: GET /api/metrics returns all calculated values
- Marketing spend input: simple form field on metrics page

---

### PHASE 4: Email Follow-Up (Post-Workshop, 1-2 hours)

**Email via Resend API**
- Send welcome email when new lead captured from website form
- Send follow-up email template from CRM (click button on contact → send email)
- Email templates stored in database:
  - Fields: name, subject, body (supports {{first_name}}, {{company}} merge fields)
  - 3 default templates: Welcome, Follow-Up, Thank You
- Email log on contact record (date sent, template used, subject)
- Resend API key stored in .env

**Setup:**
1. Sign up at resend.com (free for 100 emails/day)
2. Verify your domain or use their test domain
3. Create API key
4. Add to .env: RESEND_API_KEY=re_xxxxx

---

### PHASE 5: SMS Notifications (Post-Workshop, 1-2 hours)

**SMS via Twilio API**
- Send SMS from contact record (click button → compose message)
- SMS templates (same pattern as email templates)
- Auto-SMS option: send confirmation when lead captured from website
- SMS log on contact record
- Twilio credentials in .env: TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_PHONE_NUMBER

**Setup:**
1. Sign up at twilio.com (free trial with $15 credit)
2. Get a phone number ($1/month)
3. Each SMS costs ~$0.0079
4. Add credentials to .env

---

### PHASE 6: Notes + Tasks + Activity (Post-Workshop, 1-2 hours)

**Notes**
- Add timestamped notes to any contact
- Fields: contact_id, content, created_at
- Displayed as a timeline on the contact detail page
- AI can add notes via chat: "Add a note to Maria: She's interested in the premium package"

**Tasks / Follow-Ups**
- Fields: title, contact_id, due_date, is_complete, created_at
- Task list view on dashboard (sorted by due date)
- Overdue tasks highlighted in red
- AI can create tasks: "Remind me to follow up with Maria on Friday"
- Mark complete with checkbox

**Activity Log**
- Automatic log of all actions: contact created, deal moved, email sent, note added
- Fields: action_type, description, contact_id, created_at
- Shown on dashboard home and on individual contact pages

---

## Database Schema (SQLite)

```sql
-- Contacts
CREATE TABLE contacts (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT,
    phone TEXT,
    company TEXT,
    status TEXT DEFAULT 'Lead',
    lead_source TEXT DEFAULT 'Other',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Deals / Opportunities
CREATE TABLE deals (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    contact_id TEXT REFERENCES contacts(id),
    value REAL DEFAULT 0,
    stage TEXT DEFAULT 'New Lead',
    expected_close_date TEXT,
    won_lost_reason TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Products / Services
CREATE TABLE products (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    price REAL DEFAULT 0,
    category TEXT,
    is_active INTEGER DEFAULT 1,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Contact-Product Link
CREATE TABLE contact_products (
    id TEXT PRIMARY KEY,
    contact_id TEXT REFERENCES contacts(id),
    product_id TEXT REFERENCES products(id),
    type TEXT DEFAULT 'interested',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Notes
CREATE TABLE notes (
    id TEXT PRIMARY KEY,
    contact_id TEXT REFERENCES contacts(id),
    content TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Tasks
CREATE TABLE tasks (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    contact_id TEXT REFERENCES contacts(id),
    due_date TEXT,
    is_complete INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Email Templates
CREATE TABLE email_templates (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    subject TEXT NOT NULL,
    body TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Activity Log
CREATE TABLE activity_log (
    id TEXT PRIMARY KEY,
    action_type TEXT NOT NULL,
    description TEXT,
    contact_id TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Email Log
CREATE TABLE email_log (
    id TEXT PRIMARY KEY,
    contact_id TEXT REFERENCES contacts(id),
    template_id TEXT,
    subject TEXT,
    status TEXT DEFAULT 'sent',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- SMS Log
CREATE TABLE sms_log (
    id TEXT PRIMARY KEY,
    contact_id TEXT REFERENCES contacts(id),
    message TEXT,
    status TEXT DEFAULT 'sent',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Config (branding, marketing spend, etc.)
CREATE TABLE config (
    key TEXT PRIMARY KEY,
    value TEXT
);
```

---

## API Endpoints

### Contacts
```
GET    /api/contacts              - List all (with search query param)
GET    /api/contacts/:id          - Get one with notes, deals, activity
POST   /api/contacts              - Create
PUT    /api/contacts/:id          - Update
DELETE /api/contacts/:id          - Delete
```

### Deals
```
GET    /api/deals                 - List all (with stage filter)
POST   /api/deals                 - Create
PUT    /api/deals/:id             - Update (including stage changes)
DELETE /api/deals/:id             - Delete
```

### Products
```
GET    /api/products              - List all
POST   /api/products              - Create
PUT    /api/products/:id          - Update
DELETE /api/products/:id          - Delete
```

### Notes
```
GET    /api/contacts/:id/notes    - Get notes for contact
POST   /api/contacts/:id/notes    - Add note to contact
```

### Tasks
```
GET    /api/tasks                 - List all (sorted by due date)
POST   /api/tasks                 - Create
PUT    /api/tasks/:id             - Update / mark complete
DELETE /api/tasks/:id             - Delete
```

### Email
```
GET    /api/email/templates       - List templates
POST   /api/email/templates       - Create template
POST   /api/email/send            - Send email to contact
GET    /api/contacts/:id/emails   - Email log for contact
```

### SMS
```
POST   /api/sms/send              - Send SMS to contact
GET    /api/contacts/:id/sms      - SMS log for contact
```

### Metrics
```
GET    /api/metrics               - All calculated SaaS metrics
POST   /api/metrics/spend         - Update marketing spend
```

### AI Chat
```
POST   /api/chat                  - Send message to AI assistant
```

### Landing Page
```
GET    /                          - Public landing page
POST   /api/leads                 - Form submission (creates contact)
```

### Config
```
GET    /api/config                - Get branding config
PUT    /api/config                - Update branding
```

---

## UI Pages

### Public (Anyone Can See)
- `/` — Lead magnet page (headline + name/email form)
- `/offer` — Sales page (benefits + Stripe Checkout link button)

### Dashboard (Your Private CRM)
- `/dashboard` — Home with KPIs, recent activity, top deals
- `/dashboard/contacts` — Contact list with search + filters
- `/dashboard/contacts/:id` — Contact detail (notes, deals, emails, activity timeline)
- `/dashboard/deals` — Kanban pipeline board
- `/dashboard/products` — Product/service catalog
- `/dashboard/tasks` — Task list with due dates
- `/dashboard/metrics` — SaaS metrics with charts
- `/dashboard/email` — Email templates
- `/dashboard/settings` — Branding, API keys, config

---

## Environment Variables (.env)

```
PORT=3000
OPENROUTER_API_KEY=sk-or-xxxxx
RESEND_API_KEY=re_xxxxx
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
BUSINESS_NAME=My Business
PRIMARY_COLOR=#D4AF37
BG_COLOR=#0A0A0A
TEXT_COLOR=#F5F5F5
```

---

## What This Replaces (Go High Level Core)

| Go High Level Feature | Our CRM Equivalent | GHL Cost |
|----------------------|-------------------|----------|
| Contact management | Contacts with status + lead source | $97/mo |
| Pipeline/deals | Kanban deal board | included |
| Landing pages | Lead magnet page + sales page built in | included |
| Form capture | Lead form → auto-creates contact in CRM | included |
| Payments | Stripe Checkout link (hosted by Stripe) | free |
| Email marketing | Resend API templates | $0-20/mo |
| SMS marketing | Twilio API | ~$1/mo |
| AI chatbot | OpenRouter AI assistant | pennies |
| Analytics/reporting | SaaS metrics dashboard | included |
| Website | Landing page IS the website | included |
| **Total** | **Everything above** | **~$10/mo** |

**Go High Level: $97-297/month. This CRM: ~$10/month total.**

---

## Build Order for Workshop

1. **Phase 1** — Core CRM with contacts, deals, AI chat, dashboard (during workshop)
2. **Phase 2** — Lead magnet page + sales page with Stripe link (during workshop)
3. **Deploy** — Push to GitHub, deploy to Railway, add env variables, generate public URL
4. **Phase 3-6** — Metrics, email, SMS, notes/tasks (post-workshop homework or follow-up)

**Students leave the workshop with:**
- A branded CRM at `yourapp.up.railway.app/dashboard`
- A lead magnet page at `yourapp.up.railway.app/` capturing name + email into the CRM
- A sales page at `yourapp.up.railway.app/offer` linking to Stripe checkout
- An AI chatbot that manages contacts and deals via natural language
- The whole thing live on the internet for ~$10/month

**What they DON'T need Go High Level for anymore.**
