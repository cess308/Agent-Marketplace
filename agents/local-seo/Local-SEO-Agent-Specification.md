# Agent System Specification: The "Local Authority" SEO Agent
**Version:** 1.0
**Author:** Manus AI
**Target Audience:** Claude / Development Team
**Context:** This document is the blueprint for a multi-agent system designed to execute the "Local SEO Launch Playbook & 90-Day Index Acceleration" workflow.

## 1. System Overview & Identity
The "Local Authority" SEO Agent is an autonomous, multi-step pipeline designed to take a local service business website from "just built" to "structurally dominant and indexed." It does not build the initial website; it *audits, injects, and accelerates* the existing site and its relationship to the Google Business Profile (GBP).

**Core Mandate:** Establish perfect Entity Relevance (GBP-to-Website parity), inject Topical Relevance (editorial internal linking), and bypass the Google Sandbox via programmatic Index Acceleration.

## 2. Multi-Agent Architecture
The system is built on a "Supervisor-Worker" model (e.g., LangGraph or AutoGPT architecture). A central Supervisor orchestrates the state machine and delegates tasks to specialized Worker Agents.

### 2.1 The Supervisor Agent (The Orchestrator)
*   **Role:** Manages the overall state machine, handles human-in-the-loop (HITL) approvals, and passes context between workers.
*   **Responsibilities:**
    *   Ingest client onboarding data (URL, GBP ID, target keywords, CRM ID).
    *   Trigger the Auditor Agent and await the Gap Report.
    *   Present the Gap Report to the human operator for approval.
    *   Trigger the Editorial Agent with approved URLs.
    *   Trigger the Publisher Agent for the 3-Day Indexing Sprint.
    *   Handle error states (e.g., rate limits, failed API calls).

### 2.2 The Schema Auditor (The Validator)
*   **Role:** Programmatically validates technical SEO and JSON-LD schema coverage before launch.
*   **Responsibilities:**
    *   Scan all page types against the "Schema Coverage Standard" (e.g., `LocalBusiness`, `Service`, `FAQPage`, `ItemList`, `ImageObject`).
    *   Verify presence of critical schema fields (e.g., `copyrightNotice`, per-Question `@id`, `mainEntityOfPage`).
    *   Verify canonical tags, alt text coverage, and Open Graph tags.
    *   Output a `SchemaAuditReport` flagging any missing elements.

### 2.3 The Gap Auditor Agent (The Analyst)
*   **Role:** Scrapes and compares the GBP and the Website.
*   **Responsibilities:**
    *   Fetch current GBP categories and services via Google Places API.
    *   Crawl the website sitemap to map existing H2s and service pages.
    *   Perform a diff analysis to identify the "Core 30" gaps.
    *   Output a structured JSON `GapReport` containing missing GBP categories, missing GBP services, and missing website pages.

### 2.4 The Editorial Agent (The Injector)
*   **Role:** Modifies website code/content to establish Topical Relevance.
*   **Responsibilities:**
    *   Receive target pages (e.g., Homepage, Main Services) and a list of valid internal URLs.
    *   Read the raw text or HTML/React component.
    *   Inject natural, in-paragraph "Editorial Links" connecting high-level text to specific service/location pages.
    *   Ensure the tone remains unchanged and no code syntax is broken.
    *   Return the modified text/code for deployment.

### 2.5 The Publisher Agent (The Accelerator)
*   **Role:** Interfaces with Google Search Console (GSC) and generates ongoing content.
*   **Responsibilities:**
    *   Verify GSC ownership via DNS (or confirm existing verification).
    *   Submit the sitemap.
    *   Execute the "3-Day Manual Indexing Sprint" via the GSC Indexing API (handling the 10-URL daily quota).
    *   Generate weekly "Topical FAQs" based on local climate/geography and push them to the CMS.

---

## 3. Operational State Machine
The Supervisor moves the system through these explicit states. Transitions require specific data contracts to be fulfilled.

**State 0: Initialization**
*   Input: `ClientData` (URL, GBP credentials, CMS credentials).
*   Action: Validate credentials. Transition to State 1.

**State 1: The Schema & Gap Audit**
*   Action: Schema Auditor scans site; Gap Auditor crawls GBP and Website.
*   Output: `SchemaAuditReport` and `GapReport` JSON.
*   *HITL Gate:* Human reviews `GapReport`. Approves or modifies the recommended categories/services.
*   Transition: Upon approval, transition to State 2.

**State 2: Editorial Injection**
*   Action: Editorial Agent receives approved internal URLs and target hub pages. Injects links.
*   Output: `ModifiedContent` array.
*   *HITL Gate:* Human reviews diffs. Approves deployment.
*   Transition: Upon approval, push changes to CMS/Repo. Transition to State 3.

**State 3: Index Acceleration (Day 1)**
*   Action: Publisher Agent verifies GSC, submits sitemap, and requests indexing for Tier 1 URLs (Hubs).
*   Output: `IndexingLog` (Success/Fail per URL).
*   Transition: Wait 24 hours. Transition to State 4.

**State 4: Index Acceleration (Day 2)**
*   Action: Publisher Agent requests indexing for Tier 2 URLs (Top Geographies).
*   Output: `IndexingLog`.
*   Transition: Wait 24 hours. Transition to State 5.

**State 5: Index Acceleration (Day 3)**
*   Action: Publisher Agent requests indexing for Tier 3 URLs (Luxury/Long-Tail).
*   Output: `IndexingLog`.
*   Transition: Transition to State 6 (Maintenance).

**State 6: Ongoing Maintenance (Weekly)**
*   Action: Publisher Agent generates 1 Topical FAQ and pushes to CMS. Monitors sitemap indexation status.
*   Output: `WeeklyStatusReport`.


---

## 4. Data Schemas & Input/Output Contracts

To ensure reliable handoffs between agents, the system must enforce strict JSON schemas.

### 4.1 The `GapReport` Schema (Auditor Output)
```json
{
  "business_name": "string",
  "current_gbp_categories": ["string"],
  "recommended_gbp_categories": ["string"],
  "missing_gbp_services": [
    {
      "service_name": "string",
      "corresponding_website_url": "string"
    }
  ],
  "missing_website_pages": [
    {
      "page_topic": "string",
      "suggested_slug": "string"
    }
  ]
}
```

### 4.2 The `EditorialInjection` Schema (Editorial Input/Output)
**Input to Editorial Agent:**
```json
{
  "target_page_name": "Homepage",
  "raw_content": "string (HTML or Text)",
  "valid_internal_links": [
    {
      "keyword_topic": "Interior Painting",
      "url": "/services/interior"
    }
  ]
}
```
**Output from Editorial Agent:**
```json
{
  "target_page_name": "Homepage",
  "modified_content": "string (HTML or Text)",
  "injection_count": "number",
  "injected_links": ["string"]
}
```

### 4.3 The `IndexingBatch` Schema (Publisher Input)
```json
{
  "batch_day": "number (1, 2, or 3)",
  "urls_to_index": ["string"],
  "property_url": "string"
}
```

---

## 5. Tool Requirements & API Integrations

The agent requires specific external tools to execute the playbook. The CRM/Integration layer must provide these capabilities to the worker agents.

### 5.1 Google Business Profile API
*   **Required Endpoints:** `locations.get` (to read current categories/services), `locations.patch` (to update categories/services if authorized).
*   **Usage:** Used exclusively by the Auditor Agent to generate the `GapReport`.

### 5.2 Website Crawler & Schema Parser
*   **Required Capabilities:** Ability to fetch `sitemap.xml`, parse URLs, and extract `<loc>` tags. Ability to fetch a specific URL, parse HTML/React components, extract JSON-LD `<script>` blocks, and validate them against schema.org definitions.
*   **Usage:** Used by the Schema Auditor to validate technical SEO, by the Gap Auditor to map site architecture, and by the Editorial Agent to read content.

### 5.3 Google Search Console API
*   **Required Endpoints:** `sitemaps.submit`, `urlInspection.index.request` (Note: Google's Indexing API has specific usage limits; if the official API is restricted to Job/Broadcast data, the agent may require a headless browser integration to simulate the manual "Request Indexing" button in the GSC UI).
*   **Usage:** Used by the Publisher Agent for the 3-Day Sprint.

### 5.4 CMS / Repository Integration (e.g., GitHub API, WordPress REST API)
*   **Required Capabilities:** Ability to commit modified code (if React/Headless) or update post content (if WordPress).
*   **Usage:** Used by the Supervisor to deploy the output of the Editorial Agent and Publisher Agent (Topical FAQs).

---

## 6. Decision Logic & Error Handling

The system must handle common pitfalls gracefully without crashing the pipeline.

### 6.1 The "GSC Quota Reached" Protocol
**Trigger:** The Publisher Agent receives a `429 Too Many Requests` or quota error from GSC during the 3-Day Sprint.
**Logic:**
1.  Halt the current indexing batch immediately.
2.  Log the successfully indexed URLs.
3.  Move the remaining URLs to the top of the queue for the next day's batch.
4.  Sleep the Publisher Agent for 24 hours.

### 6.2 The "Sitemap Couldn't Fetch" Protocol
**Trigger:** The Publisher Agent submits the sitemap and GSC returns a "Couldn't fetch" status.
**Logic:**
1.  Do **not** delete and resubmit the sitemap.
2.  Perform a secondary check: Use the Crawler tool to ping the sitemap URL directly.
3.  If the Crawler receives HTTP 200 and valid XML, log the GSC error as a "UI Delay" and proceed to manual URL indexing.
4.  If the Crawler receives HTTP 404 or 500, escalate to human operator.

### 6.3 The "Editorial Syntax Error" Protocol
**Trigger:** The Editorial Agent returns `modified_content`, but it fails a basic HTML/React syntax validation check.
**Logic:**
1.  Reject the output.
2.  Re-prompt the Editorial Agent with the specific syntax error (e.g., "You broke a closing `</div>` tag").
3.  Allow a maximum of 3 retries.
4.  If it fails 3 times, output the original, unmodified content and flag the page for manual human editing.

### 6.4 The "Auto-Persist Work" Operational Principle
The agent — and any sub-agent that modifies files — must operate under a non-negotiable standard: **all changes must be committed and pushed to the source-of-truth repository (GitHub) immediately after they are made, without requiring explicit human prompting.**

*   **Rationale:** Sandbox-based agent runtimes are ephemeral. Work that exists only in a sandbox is at risk of being lost when the sandbox hibernates or is recycled. Several real-world incidents during the Beams & Dreams development confirmed this risk — work was nearly lost when a parallel agent session committed locally but failed to push.
*   **Implementation:** The Supervisor injects a system-prompt fragment into every sub-agent: *"After any file modification, run `git add`, `git commit -m '<descriptive message>'`, and `git push` before reporting back to the Supervisor. Never end a turn with uncommitted or unpushed changes. Commit messages must explain the WHY, not just the WHAT."*
*   **Enforcement:** The Supervisor verifies a clean working tree (`git status` returns nothing) before transitioning to the next state. If uncommitted changes are detected, the Supervisor halts and either prompts the responsible sub-agent to push or escalates to the human operator.
*   **Branch Discipline:** All agents must run `git fetch origin && git checkout master && git pull` at the start of every session to avoid the "orphan branch" trap (see Pitfall 4 in the Playbook).

---

## 7. Human-in-the-Loop (HITL) Approval Gates

To ensure quality and prevent rogue changes to a client's live site, the agent must pause at specific gates.

**Gate 1: Gap Audit Approval**
Before updating the GBP or creating new pages, the human operator must review the `GapReport`. They can approve the recommended categories or strike them out.

**Gate 2: Editorial Review**
Before deploying the injected internal links, the human operator is presented with a diff (Before vs. After) of the Homepage and Services hub. They must click "Approve Deployment."

**Gate 3: FAQ Content Review**
Before publishing a Weekly Topical FAQ to the live site, the human operator must review the generated Q&A for factual accuracy regarding the specific local market.


---

## 8. Build Timeline & Development Effort

Based on standard development velocities for LangGraph/AutoGPT architectures integrated into Lovable, the estimated effort to build this agent from scratch is **42–65 hours** (approximately 2–4 weeks of calendar time).

### 8.1 Effort Breakdown
*   **Scaffold (4–6 hours):** State machine, Supervisor logic, empty Worker stubs, and DB schema.
*   **Auditor Agent MVP (8–12 hours):** Sitemap crawler, GBP API integration (or manual fallback), and GapReport JSON generation.
*   **Editorial Agent MVP (6–10 hours):** Content reading, LLM injection logic, syntax validation, and retry loop.
*   **Publisher Agent MVP (10–15 hours):** GSC verification, sitemap submission, and Indexing API/headless browser integration. *(Highest risk/complexity).*
*   **HITL UI (6–10 hours):** Lovable interface for the three human approval gates with diff viewers.
*   **End-to-End Testing (8–12 hours):** Running the agent on a live site, fixing edge cases, and iterating prompts.

### 8.2 Development Pitfalls
1.  **Google Search Console Indexing API:** Google has deprecated public access to the standard "request indexing" endpoint for non-job/broadcast sites. The agent will likely require a headless browser (Playwright/Puppeteer) to simulate clicking the button in the GSC UI, or integration with a third-party indexing SaaS (e.g., IndexMeNow).
2.  **Google Business Profile API Access:** Google requires an application-and-approval process for write access to GBP.
    *   *Mitigation:* Ship the Auditor as read-only first (producing the GapReport for manual execution), then apply for write access in parallel.
3.  **Editorial Quality Control:** Getting the LLM to inject natural-sounding links without changing tone or breaking React/HTML syntax requires significant prompt iteration and fixture-based testing.

---

## 9. Release Strategy (Iterative Commercialization)

Do not wait 4 weeks to launch the full system. Build and sell iteratively.

*   **Release 1: "The Auditor" (Week 1)**
    *   *Scope:* Only the GapReport. No injection, no indexing.
    *   *Offer:* "Pay $497, get a custom Local SEO Gap Report for your business in 48 hours."
    *   *Value:* Validates demand, generates immediate revenue, and provides real client data to harden the rest of the system.
*   **Release 2: "The Accelerator" (Week 2-3)**
    *   *Scope:* Add the Publisher Agent (GSC + indexing).
    *   *Offer:* "$1,500: Gap Report + 3-Day Index Sprint."
    *   *Value:* Pure leverage—automating Google Search Console clicks is highly valuable and easily quantifiable.
*   **Release 3: "The Authority" (Week 4+)**
    *   *Scope:* Add the Editorial Agent + Topical FAQ generator.
    *   *Offer:* The full $5K "90-Day Local Authority Sprint."


---

## 10. Customer UX & Effort Analysis (For Marketing)

When marketing this agent to end-users (local business owners or agency account managers), it is critical to set accurate expectations regarding their required time investment. This is not a "magic button" that requires zero input, but it reduces a 40-hour agency engagement down to a few minutes of approval clicks.

### 10.1 The "Magic Button" Myth vs. Reality
If you market this as "Push one button and your SEO is done," users will churn when they hit the first approval gate. 
*   **The Positioning:** "You maintain total editorial control; the agent does the heavy lifting."
*   **The UX Flow:** The customer is positioned as the *Editor-in-Chief*. The agent acts as the *Researcher, Writer, and Developer*.

### 10.2 Customer Time Investment Breakdown

**Phase 1: Onboarding (One-Time Setup)**
*   **Customer Action:** Connect Google Business Profile (OAuth), connect Google Search Console (OAuth), and provide website CMS credentials (or GitHub repo access).
*   **Time Required:** 10–15 minutes.
*   **UX:** Standard OAuth flows and form fields in the Lovable dashboard.

**Phase 2: The Gap Audit Approval (Day 1)**
*   **Customer Action:** Review the `GapReport` generated by the Auditor Agent.
*   **UX:** The dashboard displays a split-screen: "Current GBP Categories" vs. "Recommended Categories to Add."
*   **Time Required:** 2–5 minutes.
*   **Input:** The customer clicks "Approve All" or toggles specific categories on/off.

**Phase 3: Editorial Injection Approval (Day 2)**
*   **Customer Action:** Review the modified website content.
*   **UX:** A visual "Diff Viewer" showing their original website text alongside the new text with injected links highlighted in green.
*   **Time Required:** 5–10 minutes.
*   **Input:** Click "Approve and Deploy."

**Phase 4: Index Acceleration (Days 3-5)**
*   **Customer Action:** None.
*   **UX:** A progress bar or dashboard widget showing "Day 1 Indexing Batch Submitted: 10/10 URLs successful."
*   **Time Required:** 0 minutes.

**Phase 5: Ongoing Maintenance (Weekly)**
*   **Customer Action:** Review and approve the weekly Topical FAQ.
*   **UX:** An email or dashboard notification: "Your agent drafted a new FAQ: *How does Arkansas humidity affect exterior paint?* Review before publishing."
*   **Time Required:** 2 minutes per week.
*   **Input:** Read the 300-word answer, click "Publish."

### 10.3 Total Customer Effort Summary
*   **First Week (Launch):** ~20 to 30 minutes total.
*   **Ongoing (Maintenance):** ~2 minutes per week.
*   **Value Proposition for Marketing:** "Get the output of a $5,000/month SEO agency for 2 minutes of your time per week."
