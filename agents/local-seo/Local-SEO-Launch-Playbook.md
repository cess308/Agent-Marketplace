# Local SEO Launch Playbook & 90-Day Index Acceleration
**Version:** 1.0
**Author:** Manus AI
**Date:** May 04, 2026

## Executive Summary
This playbook codifies the exact workflow executed for Beams & Dreams Painting into a repeatable, productizable methodology. It bridges the gap between high-level theory (like the Caleb Ulku "Core 30" strategy) and ground-level execution (DNS, SSL, React components, Search Console limits, and editorial linking).

This document is designed to be licensed, handed to a Virtual Assistant, or used as the core operating procedure for a productized Local SEO service offering. It details how to launch a local service business website with maximum structural authority, bypass the "Google Sandbox" waiting period, and establish deep topical and geographical relevance.

---

## Section 1: The Foundation (Pre-Launch Requirements)
Before a site is submitted to Google, the technical foundation must be flawless. A site launched with broken redirects or missing SSL will immediately lose trust with Google's crawlers.

### 1.1 The "Core 30+" Architecture
A standard local business website (Home, About, Contact, Services) is insufficient. To rank, the site architecture must follow a hub-and-spoke model targeting specific intersections of service and geography.

*   **The Hubs (Tier 1):** Homepage, Main Services Overview, Main Portfolio, Service Areas Directory.
*   **The Disciplines (Tier 2):** Dedicated pages for each primary service (e.g., `/services/interior`, `/services/exterior`, `/services/cabinets`, `/services/staining`).
*   **The Long-Tail Sub-Services:** Specific niche services that competitors ignore (e.g., `/services/popcorn-ceiling-removal`, `/services/deck-staining`).
*   **The Geographical Intersections (Tier 3):** Programmatically generated pages combining a service with a specific high-value geography (e.g., `/cabinet-refinishing-chenal-valley-little-rock-ar`).

**Beams & Dreams Benchmark:** The site launched with **107 indexed SEO pages**, far exceeding the standard "Core 30" baseline.

### 1.2 Technical SEO Imperatives
Every page must programmatically generate:
*   **Canonical Tags:** Self-referencing canonicals to prevent duplicate content penalties.
*   **Meta Titles & Descriptions:** Unique, keyword-rich titles (e.g., "Cabinet Refinishing in Conway, AR | Beams & Dreams").
*   **JSON-LD Schema Markup:** This is critical. The site must output `LocalBusiness` schema on the homepage and `Service` or `WebPage` schema on child pages, explicitly defining the service area, price range, and aggregate review rating. *Note: Schema markup must remain in the code (`<script type="application/ld+json">`) and not be visible to end-users on the frontend.*

---

## Section 2: Schema Standards & Comprehensive Audit
Before launch, the site must pass a programmatic audit. Missing schema or broken technical signals will cap the site's ranking potential.

### 2.1 The Schema Coverage Standard
Every page must output structured JSON-LD data. The minimum required schema types for a local service business are:
*   **`LocalBusiness` / `PaintingContractor`:** On the Homepage and Contact page. Must include `areaServed`, `priceRange`, and `aggregateRating`.
*   **`Service`:** On every service detail page. Must include `offers` and `provider`.
*   **`FAQPage`:** Must include per-Question `@id` anchors (e.g., `#are-you-licensed`) to enable Google to deep-link directly to answers in rich snippets. Must also include `mainEntityOfPage` linking to the canonical URL.
*   **`ItemList`:** On the main Services hub page. Enables Google to display the services as a rich list in search results.
*   **`ImageObject`:** Must include `copyrightNotice`, `creditText`, and `creator` fields to satisfy Google Search Console image metadata requirements.

### 2.2 The Comprehensive SEO Checklist
Beyond schema, the pre-launch audit must verify:
1.  **Canonical Tags:** Every page has a self-referencing `<link rel="canonical">`.
2.  **Alt Text:** 100% coverage on all `<img>` tags.
3.  **Open Graph / Twitter Cards:** `og:title`, `og:description`, and `og:image` present on all pages.
4.  **Robots.txt & Sitemaps:** `robots.txt` must explicitly allow crawling and reference both `sitemap.xml` and `sitemap-images.xml`. Both sitemaps must return HTTP 200 and valid XML.

---

## Section 3: The Launch Sequence (DNS & SSL)
The actual cutover of a domain is where most agencies fail, resulting in days of downtime or mixed-content warnings.

### 2.1 The DNS Configuration Standard
For modern headless deployments (like Manus, Vercel, or Netlify), the standard configuration is:
1.  **Root Domain (`example.com`):** A Records pointing to the host's load balancers (e.g., `104.18.26.246`).
2.  **Subdomain (`www.example.com`):** CNAME record pointing to the host's edge network (e.g., `cname.manus.space`).

### 2.2 The "WWW to Root" 301 Redirect
Never serve the site on both `www` and the root domain simultaneously. Choose one (usually the root) as the canonical version. The host must be configured to serve a **301 Permanent Redirect** from `www` to the root. This consolidates all SEO authority into a single domain.

### 2.3 SSL Certificate Verification (The Pitfall)
**The Problem:** When adding a custom domain to a platform, the automated SSL verifier (Let's Encrypt / Google Trust Services) often fails if the DNS is proxied through Cloudflare or if the verification check is clicked repeatedly.
**The Fix:**
1. Ensure both the root and `www` are added as separate entries in the deployment dashboard.
2. If verification hangs on "Please finish the configuration," **do not click 'Check again' repeatedly.**
3. Click **Disconnect**, wait 30 seconds to clear the stuck job, and click **Add custom domain** again.
4. Walk away for 5 full minutes. Let the background job complete.

---

## Section 3: Index Acceleration (Bypassing the Sandbox)
Google's natural crawl rate for a new domain is slow (2-6 weeks). To accelerate this, we use Google Search Console (GSC) to force manual inspection of the highest-value pages.

### 3.1 GSC Verification
Always verify using the **Domain Property** method (via DNS TXT record), not the URL Prefix method. This ensures GSC tracks all traffic across HTTP, HTTPS, root, and `www`.
*   **Action:** Add property in GSC -> Copy TXT record (`google-site-verification=...`) -> Add to DNS -> Wait 2 minutes -> Click Verify.

### 3.2 Sitemap Submission
Submit the sitemap immediately (`https://example.com/sitemap.xml`).
*   **Normal Behavior:** GSC will likely show "Couldn't fetch" initially. This is normal. Google has not crawled it yet. Do not delete and resubmit. It will resolve to "Success" within 24-48 hours.

### 3.3 The 3-Day Manual Indexing Sprint
Google rate-limits the "Request Indexing" tool to roughly 10-12 URLs per day. We must prioritize the URLs that drive the most SEO weight and revenue.

**Day 1: The Architecture Hubs (Establishes Site Structure)**
1. `https://example.com/` (Homepage)
2. `https://example.com/services` (Main Services Hub)
3. `https://example.com/portfolio` (Trust/Authority Hub)
4. `https://example.com/service-areas` (Geographical Hub)
5. `https://example.com/services/interior` (Top Discipline 1)
6. `https://example.com/services/exterior` (Top Discipline 2)
7. `https://example.com/services/cabinets` (Top Discipline 3)
8. `https://example.com/services/staining` (Top Discipline 4)

**Day 2: High-Volume / High-Intent Geographies**
1. `https://example.com/painting-contractor-little-rock-ar` (Highest Volume)
2. `https://example.com/painting-contractor-conway-ar` (Home Base)
3. `https://example.com/cabinet-refinishing-chenal-valley-little-rock-ar` (Highest Ticket Size)
4. `https://example.com/painting-contractor-maumelle-ar`
5. `https://example.com/painting-contractor-north-little-rock-ar`
6. `https://example.com/painting-contractor-bryant-benton-saline-county-ar`
7. `https://example.com/exterior-house-painting-little-rock-ar`
8. `https://example.com/interior-house-painting-little-rock-ar`
9. `https://example.com/house-painters-little-rock-ar`

**Day 3: Luxury Markets & Long-Tail Services**
1. `https://example.com/luxury-painting-edgehill-little-rock-ar`
2. `https://example.com/luxury-painting-hickory-creek-ar`
3. `https://example.com/luxury-painting-ferndale-ar`
4. `https://example.com/luxury-painting-villages-of-wellington-ar`
5. `https://example.com/painting-contractor-hillcrest-little-rock-ar`
6. `https://example.com/painting-contractor-pulaski-heights-little-rock-ar`
7. `https://example.com/painting-contractor-the-heights-little-rock-ar`
8. `https://example.com/services/deck-staining`
9. `https://example.com/before-and-after`

*After Day 3, cease manual requests. The remaining pages will be indexed naturally via the sitemap.*

---

## Section 4: The Editorial Relevance Layer
This is the differentiator. Most agencies build the pages and stop. To achieve true "Topical Relevance" (as outlined in the Caleb Ulku methodology), the site must weave contextual, in-paragraph links between pages.

### 4.1 The Problem with Navigation Links
Google discounts links found in the header navigation or footer. They are structural, not contextual. To pass true SEO authority, a link must exist within the body text of a paragraph, surrounded by relevant semantic keywords.

### 4.2 The "Three Glasses" Editorial Injection
We must inject "Editorial Links" into the Homepage and main Services pages.

**Example Injection (Homepage Manifesto):**
*   *Before:* "Ten years later we're still family-run — which means every project has our name on it..."
*   *After:* "Ten years later we're still family-run — which means every **[interior repaint](/services/interior)**, **[exterior project](/services/exterior)**, and **[cabinet refinish](/services/cabinets)** has our name on it..."

**Example Injection (Services Hub Intro):**
Add a conversational paragraph above the service grid that links to all primary services, long-tail services, and the contact page.
*   *Implementation:* "Most painting jobs land in one of four buckets. A long-overdue **[interior repaint](/services/interior)** to refresh a tired room, an **[exterior repaint](/services/exterior)** to protect siding, **[cabinet refinishing](/services/cabinets)** to remodel a kitchen, or **[deck and fence staining](/services/staining)**. We also handle the work most painters punt on — **[drywall repair](/services/drywall-repair)**, **[popcorn ceiling removal](/services/popcorn-ceiling-removal)**..."

**The Result:** The Homepage and Services Hub now act as massive authority funnels, pushing "link juice" directly to the specific service and geographical pages via highly relevant anchor text.


## Section 5: The Pitfall Library
This section documents the specific errors encountered during the Beams & Dreams launch and the exact protocols to resolve them.

### Pitfall 1: The Cloudflare Proxy Loop
*   **Symptom:** The site loads on the root domain, but `www` returns a 409 Conflict or "SSL Handshake Failed" error. The hosting dashboard shows "Please finish the configuration" for `www`.
*   **Root Cause:** The DNS provider (e.g., WordPress.com, GoDaddy) is proxying the CNAME record through Cloudflare, which blocks the host's automated SSL verification bots.
*   **Resolution:** Do not change the DNS. In the hosting dashboard (e.g., Manus), click "Disconnect" on the stuck domain entry. Wait 30 seconds. Re-add the exact same domain name. This forces a fresh, un-cached verification request that usually bypasses the block.

### Pitfall 2: The "Couldn't Fetch" Sitemap Error
*   **Symptom:** Immediately after submitting `sitemap.xml` to Google Search Console, the status shows a red "Couldn't fetch" error with 0 discovered pages.
*   **Root Cause:** This is a UI quirk in GSC, not an actual error. Google's crawler simply hasn't processed the file yet.
*   **Resolution:** Verify the sitemap is accessible by navigating to `https://example.com/sitemap.xml` in a browser. If it loads valid XML, do nothing. Do not delete and resubmit. It will resolve naturally within 24-48 hours.

### Pitfall 3: Search Console Indexing Cap
*   **Symptom:** While manually requesting indexing, the tool suddenly stops working or throws an error after ~10 URLs.
*   **Root Cause:** Google enforces an undocumented daily quota for manual indexing requests per property to prevent abuse.
*   **Resolution:** Stop immediately. Document which URLs were submitted. Wait 24 hours, then resume with the next batch according to the 3-Day Sprint schedule.

### Pitfall 4: Branch Confusion (The "Lost Work" Trap)
*   **Symptom:** An agent or developer commits work to the repository, but the live site doesn't update, or subsequent agents claim the repo is empty or contains only a single ZIP file.
*   **Root Cause:** The repository contains an orphan `main` branch (often auto-created by a ZIP upload through the GitHub web UI, or set as default by GitHub) while the actual source code lives on `master`. Because `git clone` checks out the default branch by default, every fresh agent session lands on the orphan and never sees the real codebase. The agent then either (a) refuses to work, (b) proposes destructive "replace the ZIP with my sandbox version" recovery (which would overwrite real work), or (c) commits to the orphan branch and silently diverges from the production tree.
*   **Real Incident (Beams & Dreams, May 2026):** Two parallel Manus sessions in the same day both cloned the repo, both landed on `main` (which contained only `beams-and-dreams-site-source.zip`), both incorrectly concluded the repo was "just a ZIP archive," and both nearly executed destructive recovery actions. Caught in real time by cross-session verification.
*   **Permanent Resolution Protocol (executed and verified):**
    1.  In GitHub repo settings (`Settings → Branches`), change the default branch from `main` to the real working branch (e.g., `master`). GitHub will not allow deletion of the default branch, so this step must come first.
    2.  Delete the orphan branch from the remote: `git push origin --delete main`.
    3.  Prune local stale refs: `git fetch origin --prune`.
    4.  Verify only one branch remains: `git branch -a` should show only `master` and `remotes/origin/master`.
*   **Agent Prevention (codified in Spec 6.4):** Every sub-agent must run `git fetch origin && git checkout master && git pull` at the start of every session. This eliminates branch ambiguity at the entry point and guarantees the agent operates on the canonical source tree.


---

## Section 6: The GBP Gap Audit (Entity Relevance)
A perfectly optimized website will underperform if the Google Business Profile (GBP) is misaligned. Google must see a 1:1 match between the "Entities" (categories and services) listed on the GBP and the H2 headers on the website.

### 6.1 The Category Requirement
A GBP allows one Primary Category and up to 9 Secondary Categories. Most local businesses only fill out 1 or 2.
*   **Action:** Audit the GBP and ensure all 10 category slots are utilized with highly relevant, localized terms (e.g., "Painting Contractor," "Interior Painter," "Cabinet Maker").

### 6.2 The Service Synchronization
The services listed on the GBP must exactly mirror the website's service pages.
*   **Action:** If the website has a page for `/services/popcorn-ceiling-removal`, there must be a custom service added to the GBP called exactly "Popcorn Ceiling Removal."
*   **Goal:** Achieve the "Core 30" parity — 30 distinct services listed on the GBP that link directly to the semantic structure of the website.

---

## Section 7: Post-Launch Maintenance (Days 4-90)
Once the 3-Day Indexing Sprint is complete, the focus shifts from structural optimization to authority building.

### 7.1 Topical FAQ Generation (Weekly)
To capture long-tail, low-competition search traffic, the site must continuously answer highly specific, localized questions.
*   **Workflow:** Identify 1-2 specific questions per week (e.g., "How does Arkansas humidity affect exterior paint drying times?"). Write a 300-word answer and publish it to the "Field Notes" blog or FAQ page.

### 7.2 Review Velocity (Ongoing)
Review count and velocity are massive local ranking factors.
*   **Workflow:** Implement a system to request a Google Review immediately after project completion. The goal is steady, consistent velocity (e.g., 1-2 new reviews per month), not a sudden spike of 20 reviews in one day (which triggers spam filters).

### 7.3 Citation Consistency (Month 1)
Ensure the business's Name, Address, and Phone Number (NAP) are identical across all major directories (Yelp, Houzz, BBB, Angi, Apple Maps). Inconsistencies dilute local authority.

---

## Section 8: Productization & Commercialization
This workflow is a high-value, repeatable asset. It solves a critical pain point for local service businesses: they have a website, but it generates zero leads because it lacks structural and topical relevance.

### 8.1 The Offer
**"The 90-Day Local Authority Sprint"**
*   **Target Audience:** Plumbers, HVAC, Roofers, Painters, Electricians.
*   **Deliverables:** Technical SEO overhaul, "Core 30" architecture build-out, Editorial Link Injection, 3-Day Index Acceleration, GBP Gap Audit, and 90 days of Topical FAQ generation.

### 8.2 The Execution Model (Agentic Automation)
While this playbook outlines manual execution, the entire process can be automated using a multi-agent system (similar to the Caleb Ulku framework):
1.  **The Auditor Agent:** Scrapes the client's current GBP and website, identifying the gaps in the "Core 30" architecture.
2.  **The Architect Agent:** Generates the React code (or WordPress pages) for the missing service and geographical hubs, complete with JSON-LD schema.
3.  **The Editorial Agent:** Scans the new site and injects contextual internal links into body paragraphs to establish topical relevance.
4.  **The Publisher Agent:** Interfaces with the Google Search Console API to automate the 3-Day Indexing Sprint and publishes weekly Topical FAQs.

By productizing this workflow, an agency can deliver enterprise-grade Local SEO at a fraction of the traditional labor cost.


---

## Appendix A: Prompt Templates for Agentic Workflow

If building an AI agent to execute this workflow, use these system prompts to constrain the LLM's output.

### Prompt 1: The Gap Auditor
```text
You are an expert Local SEO Auditor. Your task is to compare a client's Google Business Profile (GBP) data against their website architecture and identify gaps based on the "Core 30" strategy.

Input Data:
1. GBP Categories: [List]
2. GBP Services: [List]
3. Website H2s and Service Pages: [List]

Instructions:
1. Identify missing GBP categories (up to 10 total). Suggest localized, relevant categories they are not using.
2. Identify missing GBP services. The GBP services must perfectly match the Website H2s. List every website service that is missing from the GBP.
3. Identify missing Website pages. List any GBP service that does not have a dedicated page on the website.

Output format: Markdown tables for easy reading.
```

### Prompt 2: The Editorial Link Injector
```text
You are a Technical SEO Editor. Your task is to inject "Editorial Links" into the provided React component (or HTML text) to establish Topical Relevance.

Input Data:
1. Target Component Text: [Text]
2. Available Internal URLs: [List of valid service and location URLs]

Instructions:
1. Do not rewrite the tone, style, or meaning of the original text.
2. Find natural opportunities within the existing paragraphs to hyperlink specific service terms or locations to their corresponding internal URLs.
3. Do not create lists or "Read More" links. The links MUST be inline within the natural flow of a sentence (e.g., "Our [interior painting](/services/interior) process...").
4. Output the updated component code. Ensure no React syntax is broken.
```

### Prompt 3: Topical FAQ Generator
```text
You are a Local Content Strategist for a [Niche/Industry] business in [City, State]. Your task is to generate highly specific, localized FAQs to build Topical Relevance.

Instructions:
1. Generate 5 highly specific questions that a homeowner in [City, State] would ask about [Niche].
2. The questions MUST include local context (e.g., local weather patterns, common local architecture, local soil types). Do not generate generic questions like "How much does it cost?"
3. Write a 2-3 paragraph answer for each question. The tone must be expert, honest, and slightly editorial.
4. Naturally weave at least one internal link to a relevant service page within each answer.
```

---

## Appendix B: The Launch Day Checklist

Use this checklist to ensure zero downtime and perfect structural indexing on Launch Day.

*   [ ] **DNS Verification:** Root A records point to host. `www` CNAME points to host edge.
*   [ ] **SSL Verification:** Both Root and `www` show active SSL certificates in the hosting dashboard.
*   [ ] **301 Redirect:** Verify `http://www`, `https://www`, and `http://root` all 301 redirect to `https://root`.
*   [ ] **Sitemap Check:** Navigate to `/sitemap.xml`. Ensure it returns HTTP 200 and valid XML containing all Core 30 pages.
*   [ ] **Robots.txt Check:** Navigate to `/robots.txt`. Ensure it allows all crawling and links to the sitemap.
*   [ ] **GSC Verification:** Add Domain Property in Google Search Console via DNS TXT record.
*   [ ] **Sitemap Submission:** Submit `/sitemap.xml` in GSC.
*   [ ] **Day 1 Indexing Sprint:** Manually request indexing for the top 8-10 structural hub pages.
*   [ ] **Editorial Link Verification:** Inspect the live Homepage and Main Services page to ensure in-paragraph editorial links are present and routing correctly.

---
*End of Playbook*
