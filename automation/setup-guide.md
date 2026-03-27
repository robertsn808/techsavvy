# TechSavvy Hawaii — Automation Setup Guide

Complete step-by-step to get leads flowing from forms → Airtable → your inbox.

---

## Step 1 — Airtable Base Setup

### Create a new base called: `TechSavvy Hawaii CRM`

#### Table: `Leads`

Add these fields exactly:

| Field Name | Type | Notes |
|---|---|---|
| Name | Single line text | Primary field |
| Business Name | Single line text | |
| Email | Email | |
| Phone | Phone number | |
| Business Type | Single select | restaurant, retail, salon, auto, medical, professional, ecommerce, other |
| Monthly Volume | Single select | under_10k, 10k_30k, 30k_75k, 75k_plus |
| Current Processor | Single line text | |
| Wants Terminal | Checkbox | |
| Wants Statement Review | Checkbox | |
| Has Statement Upload | Checkbox | |
| Lead Score | Number | |
| Lead Tier | Single select | Low, Medium, High |
| Stage | Single select | New Lead, Contacted, Qualified, Proposal Sent, Closed Won, Closed Lost |
| Lead Source | Single select | calculator, apply, guide-cash-discount, guide-rate-comparison, guide-security-checklist, guide-statement-check |
| Lead Magnet | Single line text | |
| Notes | Long text | |
| Referral Source | Single select | google, social_media, referral, flyer, walk_in, other |
| Page URL | URL | |
| Submitted At | Date | Include time |

**Color code Lead Tier:**
- High → Red
- Medium → Yellow
- Low → Gray

**Create a view called "High Value Pipeline":**
- Filter: Lead Tier = High
- Sort: Lead Score descending

---

## Step 2 — n8n Setup

### Option A: n8n Cloud (easiest)
1. Sign up at n8n.io
2. Create a new workflow
3. Click the `⋯` menu → Import from file
4. Upload `n8n/main-intake-workflow.json`

### Option B: Self-hosted (if you have a server)
```bash
npm install -g n8n
n8n start
# Open http://localhost:5678
```

### After importing the workflow:

#### Configure credentials (Settings → Credentials → Add new):

1. **Airtable**
   - Type: Airtable Personal Access Token
   - Get token from: airtable.com/account → Developer hub → Personal access tokens
   - Scopes needed: `data.records:write`, `schema.bases:read`

2. **Email (SMTP)**
   - Type: SMTP
   - Use Gmail: smtp.gmail.com, port 465, SSL
   - Or use SendGrid/Mailgun for better deliverability
   - Set your FROM email address

3. **Twilio (for SMS — optional, high value leads only)**
   - Get Account SID and Auth Token from twilio.com/console
   - In the SMS node, set your Twilio phone number

#### Get your webhook URL:
1. Open the "Receive Lead" node in your workflow
2. Copy the webhook URL (looks like: `https://YOUR-N8N-URL/webhook/techsavvy-intake`)
3. Replace `YOUR-N8N-URL` in all HTML files with your actual n8n URL    https://n8n.realconnect.online/webhook-test/techsavvy-intake               https://n8n.realconnect.online/webhook/techsavvy-intake

#### Update the Airtable Base ID:
1. Go to airtable.com and open your base
2. The URL format is: `https://airtable.com/YOUR_BASE_ID/...`
3. Copy that base ID (starts with `app...`)
4. Update the `YOUR_AIRTABLE_BASE_ID` value in the workflow

---

## Step 3 — Replace All Placeholders in HTML Files

Search and replace these across all HTML files:

| Placeholder | Replace with |
|---|---|
| `https://YOUR-N8N-URL/webhook/techsavvy-intake` | Your actual n8n webhook URL |
| `YOUR@EMAIL.COM` | Your actual email |
| `YOUR-PHONE` | Your actual phone number (e.g., 808-555-1234) |
| `YOUR-SITE-URL` | Your deployed website URL |
| `YOUR-TWILIO-NUMBER` | Your Twilio phone number (e.g., +18085551234) |

**Files to update:**
- `calculator.html`
- `apply.html`
- `landing-pages/cash-discount.html`
- `landing-pages/rate-comparison.html`
- `landing-pages/security-checklist.html`
- `landing-pages/statement-check.html`
- `landing-pages/thank-you.html`
- `n8n/main-intake-workflow.json` (also update the notify email)

---

## Step 4 — Activate the Workflow

1. In n8n, open your workflow
2. Click **Activate** (top right toggle)
3. Test it by submitting the calculator form
4. Verify: Airtable record created ✅, confirmation email received ✅

---

## Step 5 — Deploy to Staging

```
staging.techsavvyhawaii.com
```

Options (all free):
- **Cloudflare Pages**: Connect your GitHub repo → deploy automatically
- **Netlify**: Drag and drop the folder → instant deploy
- **GitHub Pages**: Enable in repo settings → deploy from main branch

Test checklist before going live:
- [ ] Calculator form → Airtable record created
- [ ] Apply form → Airtable record created
- [ ] All 4 guide forms → Airtable records created
- [ ] Confirmation emails sending from correct address
- [ ] High value lead (score ≥ 40) triggers SMS + self-notification
- [ ] Thank-you page shows correct content per source
- [ ] Thank-you page CTAs link to correct pages

---

## Lead Scoring Reference

| Signal | Points |
|---|---|
| Monthly volume < $10k | +5 |
| Monthly volume $10k–$30k | +15 |
| Monthly volume $30k–$75k | +30 |
| Monthly volume $75k+ | +45 |
| Wants statement review | +25 |
| Wants terminal | +10 |
| Wants cash discount program | +10 |
| Has statement upload | +15 |
| Phone number provided | +5 |

| Score | Tier | Action |
|---|---|---|
| 0–19 | Low | Email only, add to nurture sequence |
| 20–39 | Medium | Email + follow-up call within 48h |
| 40+ | High | Email + SMS + immediate personal outreach |

---

## CORS Note

If your website is on a different domain than your n8n instance, you may need to configure CORS. The webhook node in the workflow already sends `Access-Control-Allow-Origin: *` in the response. If you still see CORS errors, set the response header in your n8n reverse proxy (nginx/Cloudflare).

---

## Files Overview

```
techsavvy/
├── calculator.html          ← Savings calculator + lead form
├── apply.html               ← Full application form
├── landing-pages/
│   ├── cash-discount.html   ← Guide opt-in → webhook
│   ├── rate-comparison.html ← Guide opt-in → webhook
│   ├── security-checklist.html ← Guide opt-in → webhook
│   ├── statement-check.html ← Guide opt-in → webhook
│   └── thank-you.html       ← Dynamic confirmation page
├── n8n/
│   └── main-intake-workflow.json  ← Import into n8n
└── automation/
    └── setup-guide.md       ← This file
```
