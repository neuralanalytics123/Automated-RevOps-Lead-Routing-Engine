# Automated B2B RevOps Lead Routing & Pipeline Hygiene Engine

An end-to-end Revenue Operations (RevOps) automation system built with **n8n**, **Google Forms**, **Google Sheets**, and **Gmail** that eliminates manual lead triage, enforces ICP-based scoring and round-robin owner assignment, and automatically flags stalled pipeline deals.

<img width="1847" height="1008" alt="Screenshot From 2026-12-12 14-53-41" src="https://github.com/user-attachments/assets/4783a8e2-8db1-455d-8a3a-36302d946bc8" />


## Architecture Overview

The system consists of two decoupled, production-active n8n workflows backed by a centralized Google Sheets CRM pipeline (`B2B_RevOps_Live_Pipeline`):

### Workflow 1: Real-Time Inbound Lead Routing & ICP Scoring (`B2B_RevOps_Lead_Routing`)
1. **Lead Intake (`Google Forms` → `Google Sheets Trigger`):** Captures inbound B2B demo and BD partnership inquiries (Company Name, Work Email, Industry Vertical, Motion Type, Estimated Annual Budget in ₹).
2. **Domain Qualification (`If` Regex Filter):** Separates free/personal domains (`@(gmail|yahoo|outlook|hotmail)\.com$`) into an automated **Nurture** track while routing verified corporate emails to **Sales Qualification (SQL)**.
3. **Dynamic ICP Scoring & Round-Robin Assignment (`JavaScript / Expressions`):**
   - Calculates a 100-point **ICP Score** weighted by target verticals (`FinTech`, `Health Tech`, `Supply Chain SaaS`, `E-Commerce Tech`), high-intent motion types (`Inbound Demo`, `BD Partner`), and Annual Contract Value (`ACV >= ₹24L` / `₹15L`).
   - Classifies leads into **Intent Tiers** (`Tier 1 - Hot`, `Tier 2 - Warm`, `Tier 3 - Nurture`), maps win probabilities, and distributes ownership evenly across sales reps via deterministic round-robin logic.
4. **CRM Logging & Instant Sales Alerts (`Google Sheets` + `Gmail`):** Appends enriched lead records to the live pipeline tracker and dispatches structured instant email alerts to the assigned rep.

### Workflow 2: Scheduled Daily Stale-Deal Hygiene Engine (`B2B_RevOps_Stale_Deal_Hygiene`)
1. **Daily Cron Trigger (`Schedule Trigger`):** Executes every morning at 9:00 AM IST.
2. **Pipeline Audit (`Google Sheets` + `If` Filter):** Scans all active rows in `B2B_RevOps_Live_Pipeline` and isolates open opportunities sitting idle in the same stage for **> 7 days** (excluding closed deals).
3. **Automated Risk Flagging & Digest (`Google Sheets Update` + `Gmail`):** Updates `Stall_Risk` to `High Risk` in the CRM tracker and sends actionable stale-deal alerts containing `Lead_ID`, `Company_Name`, `Assigned_Owner`, `Days_In_Stage`, and `ACV_INR`.

## Tech Stack
- **Orchestration:** n8n (Event-driven webhooks/triggers, Regex routing, JS scoring expressions, Cron scheduling)
- **CRM & Intake Layer:** Google Forms, Google Sheets
- **Notification Layer:** Gmail API (OAuth2)

## Repository Contents
- `workflows/B2B_RevOps_Lead_Routing.json` — Exported n8n workflow for real-time lead intake, scoring, routing, and alerts.
- `workflows/B2B_RevOps_Stale_Deal_Hygiene.json` — Exported n8n workflow for daily stale-deal detection and CRM hygiene updates.
- `docs/pipeline_schema.md` — Field definitions and scoring rules for `B2B_RevOps_Live_Pipeline`.
