# Prospecting task: pull the deduction-owner org for small CPG brands (Exa + Apollo, no credits)

## Segment
CPG brands that sell through 3rd-party retail/wholesale (the retail-deduction cohort), all in the 50–100 employee band. At this size there is often no deep finance org, so the people who own retailer/deduction money also sit in leadership, commercial, and sales. This pull captures all of them.

## Goal
For every company in the sheet, exhaustively pull people in the buckets below — junior AND senior — from Apollo and Exa, then merge into one deduped CSV. This is exhaustive-recall work: per company, re-sweep until a full pass adds zero new people.

- **Finance — the entire finance org.** Everyone from CFO down to the most junior IC: Financial Analyst, AR/AP Specialist, Staff Accountant, Bookkeeper. Covers accounting, FP&A, treasury, controllers, and the full accounts-receivable side — deductions, chargebacks, credit, collections, cash application, billing, claims, order-to-cash. Includes Sales Finance, Commercial Finance, Trade Finance, and Finance Business Partners.
- **Leadership.** COO and GM — both mandatory. CEO / President / Founder / Co-Founder / Owner — included only if the company has no COO in the final set.
- **Commercial.** Any title containing "commercial": Commercial Director, Head of Commercial, Commercial Manager, VP Commercial, Chief Commercial Officer.
- **Sales leadership.** VP / Head / Director of Sales, Chief Sales / Revenue Officer, National Account Manager, Key Account Manager.
- **Sales Ops / Retail Ops.** Sales Operations, Retail Operations, Revenue Operations (Manager / Director / Head).

**Out of scope — do not pull:** Trade Marketing; Operations / Supply Chain / Logistics / Procurement; eCommerce / Marketplace / Amazon / Digital; Marketing / Product / Engineering / HR / IT.

## Inputs
1. Company sheet (CSV) → `prospect/companies.json` via `parse_companies.py`. Each row carries company name, LinkedIn slug, website domain (used by the match guard; no target-side lookup needed).
2. Optional recall backstop: `/Users/ahadh/Claude/prospect/finance_roles_vocabulary.txt` — a 225-title finance vocabulary, used only to cross-check the audit re-sweep (step 5). Not required for the main passes.

## Sources
**Apollo — zero credits.** Only the free `mixed_people_api_search` endpoint. No enrich / match / email unlocks. Returns first name, masked last name (first + last letter), title, Apollo contact ID — no LinkedIn URL, no email. Apollo has **no per-person department filter**, so recall is driven by three levers only: `person_titles` (with `include_similar_titles: true`, the default — Apollo auto-expands each title to its synonym cluster, so you list one anchor per role, not every wording variant), `person_seniorities`, and `q_keywords`. Apollo is the completeness engine: a title/keyword pass returns everyone at the domain who matches.

**Exa** — linkedin-profile semantic search per company. A ranked top-N retriever (not an enumerator), used to enrich Apollo people with full last name + LinkedIn URL and to catch anyone Apollo's title data missed. Returns full name, title, LinkedIn profile URL.

## Apollo passes (per company)
Shared on every call: `q_organization_domains_list:[domain]`, `include_similar_titles:true`, `per_page:100`, page 1 then page 2 if `total_entries>100`. Dedupe people across all passes by Apollo `id`; keep `{apollo_id, first_name, last_name_masked, title, org_name}`. Empty → `[]`. On error, retry once then continue.

**1. Finance — title pass F1** (leadership / accounting / FP&A), `person_titles`:
`["CFO","Chief Financial Officer","Chief Finance Officer","Group CFO","Interim CFO","Fractional CFO","EVP Finance","SVP Finance","VP Finance","VP of Finance","Vice President Finance","Vice President of Finance","Finance Director","Director of Finance","Senior Director of Finance","Head of Finance","Finance Manager","Senior Finance Manager","Controller","Comptroller","Corporate Controller","Assistant Controller","Financial Controller","Plant Controller","Division Controller","Chief Accounting Officer","Director of Accounting","VP Accounting","Accounting Manager","Treasurer","Treasury Manager","VP FP&A","Director of FP&A","FP&A Manager","Financial Planning and Analysis Manager","Senior Financial Analyst","Financial Analyst","Commercial Finance Manager","Director of Commercial Finance","Sales Finance Manager","Finance Business Partner","Finance Lead"]`

**2. Finance — title pass F2** (AR / deductions / credit / collections / cash-app), `person_titles`:
`["AR Manager","Accounts Receivable Manager","AR Analyst","AR Specialist","Accounts Receivable Analyst","Accounts Receivable Specialist","Deductions Manager","Deductions Analyst","Deductions Specialist","Cash Application Specialist","Cash Application Manager","Cash Applications Analyst","Credit Manager","Credit Analyst","Credit and Collections Manager","Collections Manager","Collections Specialist","Collections Analyst","Chargeback Analyst","Claims Specialist","Claims Manager","Order to Cash Manager","Billing Specialist","Billing Manager","Customer Finance Manager","Customer Financial Services Manager"]`

**3. Finance — keyword + abbreviation passes** (`q_keywords`, one token per call; catches titles the lists miss):
roots — `finance, financial, controller, accounting, accountant, FP&A, receivable, payable, deduction, chargeback, credit, collections, cash, treasury, billing, revenue, claims, trading, sales finance, business partner`;
abbreviations — `AR, A/R, AP, A/P, CFM, FD` (word-boundary guarded in the classifier: "AR" must not match the state code in "LA/AR Market Manager"; "FD" must not match inside another word).
The standalone `controller` keyword pass is mandatory and non-skippable.

**4. Leadership / commercial / sales / ops — title pass L1** (the mandatory non-finance roles; primary path for them), `person_titles`:
`["Chief Operating Officer","COO","General Manager","Chief Executive Officer","CEO","President","Founder","Co-Founder","Owner","Chief Commercial Officer","Commercial Director","Head of Commercial","VP Commercial","Commercial Manager","Chief Revenue Officer","Chief Sales Officer","VP Sales","Head of Sales","Sales Director","National Account Manager","Key Account Manager","Sales Operations Manager","Director of Sales Operations","Retail Operations Manager","Revenue Operations Manager"]`

**5. Leadership seniority sweep — safety net.** ONE pass, `person_seniorities:["owner","founder","c_suite","partner","vp","head","director"]`, no title filter. Backstop for any leader whose title wording pass 4 missed; at 50–100 employees it returns the whole senior team (~5–20 people) in one call. Classify the result into the buckets and drop non-target functions. (On company 1, confirm `head` / `owner` / `founder` actually return rows; pass 4 is the primary path if Apollo ignores a token.)

**6. Keyword stragglers** (`q_keywords`, one token per call): `commercial, general manager, national account, key account, sales operations, retail operations`.

## Exa passes (per company)
6 cluster queries, `type:"auto"`, `category:"linkedin profile"`, `numResults:25–30`, `contents.text.maxCharacters:1200`. Dump each raw response to `prospect/raw/` before filtering; `head -c 150` to check; on `"error"` or empty, retry once.
- **Finance leadership:** `"<CO> CFO chief financial officer VP finance finance director controller chief accounting officer FP&A treasurer"`
- **Finance AR / deductions:** `"<CO> accounts receivable deductions chargeback cash application credit collections order to cash billing accounts payable"`
- **Finance controller-weighted:** `"<CO> controller financial controller corporate controller assistant controller plant controller cost accountant staff accountant"`
- **Leadership / commercial:** `"<CO> COO chief operating officer general manager president founder commercial director head of commercial chief commercial officer"`
- **Sales:** `"<CO> VP sales head of sales sales director national account manager key account manager chief revenue officer"`
- **Sales / retail ops:** `"<CO> sales operations manager retail operations revenue operations director sales ops"`

## Exa company-match guard
Exa fuzzy-matches on company name and sometimes returns profiles from a DIFFERENT company (a search for "Dansko" returns a Controller at the unrelated "Dansko Foods"). The company NAME is never trusted to CONFIRM a match — it is only a GATE to throw out obvious fuzz. Identity is confirmed on two IDs from the profile's CURRENT company:

1. **LinkedIn slug — EXACT match.** The profile's current-company slug must EQUAL the target's slug. No prefix / "starts-with" / partial tolerance: `dansko-foods-ltd-` does NOT match `dansko`. Exa truncates profile text and can cut a slug mid-string — a cut or garbled slug counts as "not obtained", never a force-match.
2. **Domain — EXACT match, resolved by WEB SEARCH (no Apollo credits).** Exa does not return the employer domain. ONLY when the slug is not exact, resolve the candidate company's domain via `WebSearch "<company> official website"`, take the company's own website domain, and root-domain-compare to the target. Do NOT use Apollo company search for this — it bills 1 credit per company; a web search does not.

The target's slug and domain are already in the input sheet — no lookup needed on the target side.

**Decision, per Exa contact** (slug is checked first because it is free):
- Slug is an **EXACT match** → **KEEP** (no web search).
- Slug is NOT exact → is the candidate company NAME even plausibly the target (shares its distinctive tokens)?
    - **Not plausible** (unrelated name = pure Exa fuzz) → **REJECT**, no web search.
    - **Plausible** → resolve the domain by web search and compare:
        - domain **EQUALS** target → **KEEP**.
        - domain present and **DIFFERENT** → **REJECT** (proof of a different company — this is what stops Dansko Foods, Sorel Forge, Eagle Creek Renewable, etc.).
        - domain **cannot be resolved** → **KEEP-BUT-FLAG**: keep the contact with `Needs Review` = `Y`.
- Rejected contacts go to `prospect/raw/exa_company_mismatches.csv` with the evidence + verdict. `Needs Review = Y` is the ONLY case that auto-keeps without a passing check. Nothing is silently discarded.

## Inclusion rules (applied deterministically in the merge)
- Finance: every level, all of it — Analyst, Associate, Specialist, AR/AP clerk, Staff Accountant, Bookkeeper, up through CFO. Sales / Commercial / Trade Finance and Finance Business Partners: in.
- COO: in. GM: in. Any "commercial" title: in. Sales leadership (VP / Head / Director of Sales, CSO / CRO, National / Key Account Manager): in. **VP Sales: in.** Sales Ops / Retail Ops / Revenue Ops: in. Map CCO → commercial; CRO / CSO → sales.
- **CEO / President / Founder / Co-Founder / Owner: included only if the company has no COO in the final set.**
- Out: Trade Marketing; Operations / Supply Chain / Logistics / Procurement; eCommerce / Marketplace / Amazon / Digital; Marketing / Product / Engineering / HR / IT.

## Dedupe (Exa vs Apollo)
Apollo masks the last name and has no LinkedIn URL, so the match key is: normalized first name + normalized role title + first letter and last letter of last name. **Exa wins:** if a person appears in both, keep the Exa row (full last name + LinkedIn URL) and carry the matched Apollo Contact ID onto it. Title normalization: lowercase, strip punctuation, expand abbreviations (CFO = Chief Financial Officer, VP = Vice President, Sr = Senior, etc.). If first name + last-name letters match but titles only partially match, do NOT auto-drop — keep both rows and flag them in a `review_flag` column.

## Output
One CSV at `/Users/ahadh/Downloads/Ratio_cpgretail_contacts_<batch>.csv` with EXACTLY these columns:

| Column | Exa rows | Apollo-only rows |
|---|---|---|
| First Name | yes | yes |
| Last Name | full | masked (e.g. "S....h") |
| Role / Title | yes | yes |
| Company Name | yes | yes |
| Linkedin profile URL | yes | empty |
| Company Linkedin Page URL | yes | yes |
| Company Website URL | yes | yes |
| E-mail ID | empty | empty (no credits used) |
| Apollo Contact ID | filled if matched, else empty | yes |
| Needs Review | `Y` only when auto-kept unverified (no slug AND no domain obtainable); else empty | empty |
| Function | which bucket pulled them: `finance` / `leadership` / `commercial` / `sales` / `sales-ops` | same |

Plus a `_SUMMARY.csv`: per-company counts by bucket (finance / leadership / commercial / sales / sales-ops / final) and whether a COO was found (drives the CEO rule).

## Process
1. Parse company sheet, normalize domains.
2. Fan out subagents in batches of 4–8 companies; each runs all Apollo + Exa passes and dumps raw JSON to `prospect/raw/` before any filtering.
3. Company-match guard on every Exa contact (slug-exact, else web-search domain; KEEP / REJECT / Needs-Review).
4. One deterministic merge: classify each person into a bucket, drop non-target functions, apply CEO-only-if-no-COO, dedupe, write output. No LLM judgment in the merge.
5. Per-company audit: re-scan raw dumps for target titles the classifier dropped (cross-check against the finance vocabulary backstop).
6. Exhaustiveness loop per company: re-sweep until a full pass adds zero new people.

## Guards
- Strict company matching on distinctive tokens (no single-shared-word matches; "Five Rivers Hospitality" is not "Five Rivers Cattle Feeding").
- Apollo follows parent domains — org-name fuzzy guard drops wrong-company rows and flags the company.
- Word-boundary regex on abbreviations (CCO must not match inside "aCCOuntant").
- **Controller disambiguation: "Controller" counts as finance ONLY when financial — Financial / Corporate / Assistant / Plant / Division / Group / Cost / Credit Controller, or a bare "Controller" in a finance / accounting context. Exclude non-financial controllers (Quality, Production, Inventory, Stock, Material, Document, Project, Process Controller), common at brands that run a plant.**
- Exa stale-role guard: keep only the person's current primary role; if Exa shows they've left, drop their stale Apollo row too.
- **Email-domain gate — applies the moment an email is attached (e.g. at enrichment; this pull itself leaves E-mail ID empty):** the email's domain must equal the row's Company Website URL domain, or reject the row. Extends "strict company matching" to the email itself — this is what stops a *Pat McGrath Cosmetics* row going out at `@dsanddurga.com`. If a sub-brand resolves to a known parent/holdco domain (e.g. First Aid Beauty→`pg.com`, Skylar→`starcobrands.com`), keep it with `Needs Review = Y` instead of sending blind.
- **Employment currency, not just presence:** LinkedIn/Apollo data lags, so the stale-role guard alone misses departures the source has not caught yet. Re-verify the current employer for any contact older than ~90 days before it enters a campaign, and parse "no longer here — contact X@…" auto-replies to swap in the named successor.
- `manual_adds.json` / `manual_removes.json` for overrides.
