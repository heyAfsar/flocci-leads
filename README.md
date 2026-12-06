# Flocci Leads

**Put a serious prospecting engine behind your team.**

Discover Indian businesses from MCA registries, directories, and live crawls, inspect qualification reasons before revealing contacts, and work a prioritised 4-tier call queue with tailored outreach scripts.

![Cover](cover.png)

- **Live App:** [https://leads.flocci.in](https://leads.flocci.in)
- **Interactive Guide & Pages:** [https://heyafsar.github.io/flocci-leads/](https://heyafsar.github.io/flocci-leads/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Free Credits:** [https://account.flocci.in/plans](https://account.flocci.in/plans) (Free to start: 1,000 Founders Gift credits + 500 free monthly credits)

---

## A Day Inside Flocci Leads

### Before: Stale Spreadsheets and Dead Numbers
It is 10:00 AM. Your sales team needs 50 active manufacturing companies in Pune with reachable decision-makers. You open a Western B2B lead database built for US SaaS companies. Half the Indian SMBs you care about are missing entirely, the few listings that exist have disconnected landlines from 2019, and you burn credits unlocking contacts before you even know whether the company is active or a fit. Worse, once you export a CSV, your reps still have to figure out who to call first, what to say on WhatsApp versus a cold call, and where yesterday's follow-up promises went.

### After: Discover, Qualify, Reveal on Demand, and Dial
At 10:00 AM inside **Flocci Leads**, you type a plain-English query: *"HR heads at manufacturing companies in Pune"*.

1. **10:01 AM - Multi-Source India-First Discovery:** Flocci Leads parses your query into entity-aware filters and fans out across the MCA company registry (CIN, incorporation date, authorized capital, active status, registered directors), OpenStreetMap, Google Places, Indian business directories, and live website crawls. Within seconds, verified companies and decision-makers appear, deduplicated and ranked.
2. **10:04 AM - Qualification with Clear Reasons:** Every prospect shows Urgency, Contactability, and Conversion Likelihood sub-scores, an overall grade (`A+` to `C`), and a plain-English explanation of why they matched. Phone numbers and emails remain masked so you never waste credits on low-fit records.
3. **10:06 AM - Controlled Contact Reveals:** You inspect the source and qualification reasons for your top 20 prospects, reveal contacts only for the ones worth calling, and import them into a named list.
4. **10:10 AM - 4-Tier Prioritised Call Queue & AI Scripts:** Your reps open the call queue, which automatically sorts follow-ups due first, then hot uncalled leads, no-answer retries, and warm unworked prospects. For each call, Flocci Intelligence generates cold-call openers, WhatsApp messages, and email pitches in four selectable tones (Assertive, Consultative, Friendly, Direct). Dispositions, snoozed follow-up tasks, and pinned notes land on a unified timeline.

No stale spreadsheets. No wasted reveal credits. No dropped follow-ups.

---

## Customer-Facing Functional Guide

### 1. Natural-Language & Multi-Source Discovery
- **Plain-English Search Parsing:** Type target roles, cities, industries, and intent signals. Flocci Leads translates your prompt into structured discovery filters automatically.
- **Entity-Aware Connector Cascade:** Pulls live signals from the MCA company registry (CIN, incorporation status, authorized capital, directors), OpenStreetMap, Google Places, Indian business directories, open-data registries, and live website crawls.
- **Reverse Lookup & URL Scrape:** Paste a company website or email domain to run a targeted lookup and surface corporate contacts and leadership signals.
- **Async Job Queue & Graceful Degradation:** Large discovery runs execute asynchronously with progress tracking, and every connector degrades cleanly without breaking your search if an upstream source is rate-limited.

### 2. Qualification with Reasons (A+ to C)
- **Three Sub-Scores:** Every lead is evaluated across **Urgency**, **Contactability**, and **Conversion Likelihood**.
- **Transparent Explanations:** Each grade (`A+`, `A`, `B`, `C`) includes an automated written explanation and a suggested next action so reps know why a lead sits at the top of the queue.

### 3. Controlled Contact Reveals
- **Masked by Default:** Phone numbers and emails stay hidden until a rep explicitly chooses to reveal them after reviewing company fit and data sources.
- **Reveal Audit Trail:** Every reveal increments a persisted `revealCount` so teams maintain full visibility and control over contact extraction.

### 4. Prioritised 4-Tier Call Queue
- **Automatic Queue Ordering:**
  1. **Follow-up Due:** Scheduled callbacks ranked by due time with overdue indicators.
  2. **Hot Uncalled:** High-fit unworked prospects (`fit score >= 80` or hot status).
  3. **No-Answer Retry:** Prospects ready for a follow-up dial attempt.
  4. **Warm Unworked:** Qualified prospects (`fit score >= 60` or `A`/`B` grade).
- **One-Click Call Dispositions:** Log outcomes (`interested`, `follow_up`, `no_answer`, `not_interested`) to update lead status, write a timeline audit entry, and automatically schedule follow-up tasks.

### 5. AI Outreach Scripts (4 Tones)
- **Channel-Ready Copy:** Generate cold-call openers, WhatsApp messages, and email pitches tailored to the prospect's role, industry, and company size.
- **Four Selectable Tones:** Switch between **Assertive**, **Consultative**, **Friendly**, and **Direct** depending on the buyer persona.

### 6. Task Board, Snooze & Unified Timeline
- **Live Task Board:** Filter tasks by status, priority, and due date across your team's pipeline.
- **Real Lead Snoozing:** Snooze a lead or task until a specific date/time; snoozed leads stay out of the active call queue and automatically wake when due.
- **Reverse-Chronological Timeline:** View every call, note, task, import, and status change in one feed, with pinned notes at the top.

### 7. Lead Lists & 4-Tier CSV Deduplication
- **Named Folders & Lists:** Organize campaigns into custom lists with per-list totals, called counts, interested counts, and conversion rates.
- **Smart CSV Import:** Stream-parse existing spreadsheets with automatic column mapping, preview counts (new, duplicate, error) before committing, and 4-tier deduplication:
  - Exact phone match (99% confidence)
  - Exact email match (98% confidence)
  - Exact LinkedIn URL match (95% confidence)
  - Fuzzy company + name match (70% confidence)

### 8. Performance Analytics
- **Live Sales Metrics:** Track total leads, calls today, interested count, hot leads, a 7-day call-volume chart, recent activity, and a team leaderboard.

---

## Showcase

![Showcase](hero.png)

---

## Flocci Leads Inside the Flocci Ecosystem

Flocci Leads connects prospecting directly to the rest of your Flocci workflow.

- **Sibling Products:**
  - **Flocci Projects:** Follow-up status transitions feed downstream project tasks through `leads_followup_to_projects`, turning interested prospects into structured execution without manual handoffs.
  - **Flocci Pulse:** Saved research segments emit `audience.segment@1` context cues that can be consumed directly in Pulse surveys and market-research waves without re-running paid searches.
  - **Flocci Calendar, Notes & Library:** Keep discovery briefs, call prep notes, and scheduled demos aligned under one workspace.
- **Flocci Graph & Flocci Graph Search ([search.flocci.in](https://search.flocci.in)):**
  - Leads emits privacy-safe operational events (`leads.search.completed`, `leads.prospect.created`, `leads.prospect.enriched`, `leads.prospect.status_changed`). Search query text and prospect names, emails, phones, and companies never enter the Graph.
  - Use **Flocci Graph Search** to inspect discovery volume, provider mix, and pipeline conversion across your Flocci workspace, and open compact Leads panels inline.
- **Flocci Intelligence:**
  - Powers natural-language query parsing, company-seed discovery, qualification scoring, and 4-tone cold-call, WhatsApp, and email script generation.
- **Unified Flocci Account & Plans ([account.flocci.in/plans](https://account.flocci.in/plans)):**
  - Sign in once with your Flocci Account. Start free with **1,000 Founders Gift credits + 500 free monthly credits**.

---

## How Flocci Leads Compares

| Capability | Flocci Leads | Apollo.io | ZoomInfo |
|---|---|---|---|
| **India SMB & MCA Registry Coverage** | Built-in MCA registry (CIN, capital, directors), Indian directories & live crawls | Weak coverage outside US/EU tech | Enterprise US/EU focus; limited Indian SMB depth |
| **Pricing & Free Start** | Free to start (1,000 Founders Gift + 500/mo credits); pay-as-you-go | Per-seat subscriptions + strict export caps | Expensive annual enterprise contracts |
| **Qualification Transparency** | Urgency, Contactability & Conversion scores with written reasons | Basic keyword filters; no fit explanation | Intent add-ons at enterprise tiers |
| **Contact Reveal Control** | Masked by default; inspect fit & sources before revealing | Credits burned on bulk list exports | Bulk seat/credit commitments |
| **Outbound Execution** | Built-in 4-tier prioritised call queue, snooze & AI call/WhatsApp scripts | Separate sequences; no WhatsApp/India call queue | Data-only unless bundled with extra tools |
| **Cross-App Ecosystem** | Native Flocci Graph, Graph Search, Projects & Pulse cues | Isolated sales stack | Isolated sales stack |

---

## Get Started

- **Launch Flocci Leads:** [https://leads.flocci.in](https://leads.flocci.in)
- **Read the Live Showcase Page:** [https://heyafsar.github.io/flocci-leads/](https://heyafsar.github.io/flocci-leads/)
- **Explore Plans & Free Credits:** [https://account.flocci.in/plans](https://account.flocci.in/plans)
- **Discover the Flocci Suite:** [https://flocci.in](https://flocci.in)

---

Part of [Flocci Technologies](https://flocci.in).
