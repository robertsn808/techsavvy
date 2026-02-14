# CRM Setup Guide

Set this up in your CRM of choice (HubSpot, Pipedrive, Zoho, Close, or even a spreadsheet).

---

## Pipeline Stages

Create a pipeline with these stages (in order):

| # | Stage | Description | Trigger to Move |
|---|-------|-------------|-----------------|
| 1 | **New Lead** | Uncontacted lead | Lead added from any channel |
| 2 | **Contacted** | Reached out, awaiting response | First touch completed |
| 3 | **Qualified** | Decision-maker confirmed, has need | Confirmed authority + interest |
| 4 | **Statement Requested** | Asked for statement | Request sent |
| 5 | **Statement Received** | Have statement in hand | Statement received |
| 6 | **Analysis Delivered** | Sent statement breakdown | Analysis sent |
| 7 | **Proposal Sent** | Formal proposal delivered | Proposal sent |
| 8 | **Negotiation** | Discussing terms | Back-and-forth on terms |
| 9 | **Won** | Signed, boarding/setup | Agreement signed |
| 10 | **Lost** | Dead lead | Declined or unresponsive |
| 11 | **Nurture** | Not now, follow up later | "Not right now" response |

---

## Lead Fields (Required)

Create these custom fields for every lead:

### Basic Info
| Field | Type | Notes |
|-------|------|-------|
| Business Name | Text | Required |
| Business Address | Text | Full address |
| Business Type / Vertical | Dropdown | Restaurant, Retail, Salon, Auto, Medical, Convenience, Professional Services, E-Commerce, Other |
| Website | URL | If available |

### Contact Info
| Field | Type | Notes |
|-------|------|-------|
| Decision Maker Name | Text | The person who signs |
| Decision Maker Role | Text | Owner, Manager, CFO, etc. |
| Phone | Phone | Best number to reach them |
| Email | Email | Primary email |
| Best Time to Contact | Text | e.g., "Mornings" or "After 2pm" |

### Current Situation
| Field | Type | Notes |
|-------|------|-------|
| Current Processor | Text | e.g., "Square", "First Data", "Unknown" |
| Monthly Card Volume (Est.) | Currency | Rough estimate is fine |
| Current Equipment/POS | Text | e.g., "Clover", "Verifone VX520", "Toast" |
| Contract End Date | Date | If known |
| Has ETF | Yes/No/Unknown | Early termination fee |

### Pain Points (Multi-Select or Checkboxes)
| Option |
|--------|
| High fees / overcharging |
| Hidden fees / confusing statement |
| Outdated equipment |
| Slow funding / deposits |
| Poor customer service |
| Chargebacks / fraud |
| Contract issues |
| Want cash discount program |
| Other |

### Source & Tracking
| Field | Type | Notes |
|-------|------|-------|
| Lead Source Channel | Dropdown | Referral Partner, Networking, Social Media, Direct Prospecting, Lead Magnet |
| Lead Source Detail | Text | e.g., "BNI Chapter", "LinkedIn post", "Walk-in on Main St" |
| Referral Partner Name | Text | If from a partner |
| Lead Magnet Downloaded | Dropdown | Top 10 Statement Check, Cash Discount Explained, Security Checklist, Rate Comparison |

### Pipeline Management
| Field | Type | Notes |
|-------|------|-------|
| Next Step | Text | e.g., "Call Tuesday", "Send proposal" |
| Next Step Date | Date | When to follow up |
| Statement Received Date | Date | When statement came in |
| Proposal Sent Date | Date | When proposal was sent |
| Won/Lost Date | Date | Close date |
| Won Monthly Volume | Currency | Actual volume when closed |
| Lost Reason | Dropdown | Stayed with current, Went with competitor, Price, Timing, No response, Other |

### Notes & Attachments
| Field | Type | Notes |
|-------|------|-------|
| Notes | Long Text | Conversation log, objections, etc. |
| Attachments | File | Statement PDFs, proposals, etc. |

---

## Automation Rules (If Your CRM Supports It)

### Auto-Reminders
- If stage = "Statement Requested" and no activity for 3 days → Reminder to follow up
- If stage = "Proposal Sent" and no activity for 5 days → Reminder to follow up
- If stage = "Nurture" → Schedule follow-up task for 30 days out

### Auto-Tagging
- If Lead Source Channel = "Lead Magnet" → Tag with lead magnet name
- If Lead Source Channel = "Referral Partner" → Tag with partner name

### SLA Alerts
- If Lead Source Channel = "Lead Magnet" and stage = "New Lead" for > 24 hours → Alert (24-hour follow-up rule!)

---

## Views to Create

### Active Pipeline
- Stages: Everything except Won, Lost, Nurture
- Sort by: Next Step Date (ascending)

### Follow-Up Today
- Filter: Next Step Date = Today
- Sort by: Time

### Hot Leads
- Filter: Stage = "Statement Received" OR "Analysis Delivered" OR "Proposal Sent"
- Sort by: Next Step Date

### Lead Magnet Leads (Urgent)
- Filter: Lead Source Channel = "Lead Magnet" AND Stage = "New Lead"
- Sort by: Created Date (oldest first — these need to be contacted within 24 hours!)

### Nurture List
- Filter: Stage = "Nurture"
- Sort by: Next Step Date

### Won This Month
- Filter: Stage = "Won" AND Won/Lost Date = This Month
- Sort by: Won Monthly Volume (descending)

### Lost This Month
- Filter: Stage = "Lost" AND Won/Lost Date = This Month
- Group by: Lost Reason

---

## Weekly Review Process

Every week (suggest: Friday afternoon or Monday morning):

1. **Check Lead Magnet Leads** — Anyone sitting in "New Lead" > 24 hours? Contact immediately.

2. **Review "Follow-Up Today" View** — Clear your tasks for the day.

3. **Move Stale Deals** — Anything in "Proposal Sent" or "Negotiation" for > 2 weeks with no response? Either re-engage or move to Nurture/Lost.

4. **Update Nurture List** — Anyone in Nurture ready for a check-in? Schedule it.

5. **Log Your Numbers** — Use the Weekly KPI Sheet to track performance.

---

## CRM Recommendations

If you don't have a CRM yet:

| Tool | Best For | Price |
|------|----------|-------|
| **HubSpot Free** | Starting out, good integrations | Free |
| **Pipedrive** | Sales-focused, simple pipeline | $15/mo |
| **Close** | Calling-heavy workflows | $29/mo |
| **Zoho CRM** | Budget-friendly, lots of features | $14/mo |
| **Airtable** | Spreadsheet + database hybrid | Free/$10/mo |
| **Google Sheets** | Free, simple, manual | Free |

For this pipeline, even a well-structured Google Sheet works — the key is consistency, not software.
