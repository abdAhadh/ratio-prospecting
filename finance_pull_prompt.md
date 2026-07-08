# Prospecting task: pull ALL finance people for a company list (Exa + Apollo, no credits)

## Goal
For every company in the uploaded company sheet, find ALL finance people - the entire finance org, junior AND senior, not just decision-makers. CFO down to Finance Analyst / AR Specialist / Accountant. If Sales Finance exists in the company, they're in. Pull from BOTH Exa and Apollo, then merge into one deduped CSV.

This is exhaustive-recall work, not a sample. For each company, keep running passes until a full re-sweep finds zero new people. A company is not "done" because the first batch of passes returned results.

## Inputs
1. Company sheet: uploaded in chat (CSV). Parsed to `prospect/companies.json` via `parse_companies.py`.
2. Role vocabulary: `/Users/ahadh/Claude/prospect/finance_roles_vocabulary.txt` (225 unique titles distilled from my manually-prospected CRM, raw copy at `finance_roles_raw.csv`). This is the universe of what counts as "finance people". Use it to build the search keyword passes so recall is exhaustive.

## Sources
**Apollo - zero credits.** Only the free `mixed_people_api_search` endpoint. No `people_match`, no enrichment, no email unlocks. Free search returns: first name, masked last name (first + last letter), title, Apollo contact ID. No LinkedIn URL, no email.

**Exa** - linkedin-profile entity searches per company. Returns full name, title, LinkedIn profile URL.

## Coverage (per company)
Apollo: one `q_keywords` pass per keyword root, scoped to the company domain. Roots derived from the vocabulary file:
`finance, financial, controller, accounting, accountant, FP&A, receivable, payable, deduction, chargeback, credit, collections, cash, treasury, billing, revenue, claims, trading, sales finance, business partner`

**Abbreviation passes** (bare abbreviations the word roots miss): `AR, A/R, AP, A/P, CFM, FD`. Word-boundary guarded in the classifier (past gotcha: "AR" false-matches the state abbreviation in titles like "LA/AR Market Manager"; "FD" must not match inside other words). These catch titles like "Senior AR Manager", "AP/AR Manager", "Senior E-Commerce AR Specialist", "CFM".

**Controller roles get special attention** (missed in past runs): the standalone `controller` keyword pass is mandatory and non-skippable for every company, AND verbatim title passes for the controller family: Controller, Financial Controller, Group/Corporate/Assistant/Business/Commercial/Sales/Trading/Regional/Plant/Cost Controller, VP Controller, Credit Controller. Same for the VP/Director family: VP of Finance, Vice President Finance, Vice President of Finance, SVP/EVP Finance, Finance Director, Director of Finance, Head of Finance - all variants count, title wording differences never exclude anyone.

Plus one commercial pass: Commercial Director + Head of Commercial (always in scope, wording variants of the same role) and the fallback execs (Co-Founder, CRO, COO - collected for every company, but only included in output per the scope rules below).

Exa: 5 cluster queries per company, at least 3 finance-weighted, one of them controller-weighted, same vocabulary.

**Exa company-match guard:** Exa fuzzy-matches on company name and sometimes returns profiles from a DIFFERENT company (e.g. a search for "Dansko" returns a Financial Controller at the unrelated "Dansko Foods"). The company NAME is never trusted to CONFIRM a match — but it IS used as a GATE to throw out obvious fuzz (see decision). Identity is confirmed on two IDs, resolved from the profile's CURRENT company:

1. **LinkedIn slug — EXACT match.** The profile's current-company LinkedIn slug (from the profile text) must EQUAL the target's slug. No prefix / "starts-with" / partial tolerance: `dansko-foods-ltd-` does NOT match `dansko`. (Exa truncates profile text and can cut a slug mid-string — a cut or garbled slug counts as "not obtained", never as a force-match.)
2. **Domain — EXACT match, resolved by WEB SEARCH (no Apollo credits).** Exa does NOT return the employer's website domain. ONLY when the slug is not an exact match, resolve the candidate's domain with a web search on the profile's current-company name (e.g. `WebSearch "Bunn-O-Matic Corporation official website"`), take the company's own website domain from the results, and root-domain-compare it to the target's domain. Do NOT use Apollo company search for this — it bills 1 credit per company; a web search does not.

The target's slug and domain are already in the input company sheet — no lookup needed on the target side.

**Decision, per Exa contact** (REPLACES the old "at least one check passes" OR-logic; slug is checked first because it is free):
- Slug is an **EXACT match** → **KEEP** (no web search needed).
- Slug is NOT exact → check whether the candidate company NAME is even plausibly the target (shares its distinctive name tokens):
    - **Not plausible** (unrelated name = pure Exa fuzz) → **REJECT**, with no web search.
    - **Plausible** → resolve the domain by web search and compare to the target domain:
        - domain **EQUALS** target → **KEEP**.
        - domain present and **DIFFERENT** → **REJECT** (proof of a different company — this is what stops Dansko Foods, Sorel Forge, Eagle Creek Renewable, etc.).
        - domain **cannot be resolved** → **KEEP-BUT-FLAG**: keep the contact in the output sheet with `Needs Review` = `Y`.
- Rejected contacts go to `prospect/raw/exa_company_mismatches.csv` with the evidence + verdict, and only enter the sheet via approval (alias / `manual_adds.json`). `Needs Review = Y` is the ONLY case that auto-keeps without a passing check. Nothing is silently discarded.

**Exhaustiveness loop:** after the merge + audit for a company, run a re-sweep (fresh keyword passes + audit of raw dumps for anything the classifier dropped). If the re-sweep surfaces ANY new person, merge them in and sweep again. A company is only done when a full sweep adds zero new contacts.

Every raw API response gets dumped to `prospect/raw/` before any filtering, so passes are additive and auditable.

## Scope rules
- Junior + senior both in: Analyst, Associate, Specialist, Senior Accountant, AR/AP clerks - all kept.
- Pure Accounts Payable titles: in.
- Sales Finance, Commercial Finance, Trade Finance, Finance Business Partners: in.
- Commercial Director: always in.
- VP Sales: out.
- Co-Founder / CRO / COO: included ONLY if for that company (a) we found 1 or 0 finance people, or (b) we found exactly 2 finance people and both are junior (IC-level: Analyst/Associate/Specialist/Accountant/Coordinator - no Manager/Director/VP/Head/Controller/C-level in title). Otherwise dropped. The merge script applies this rule deterministically; collection happens for every company regardless.

## Dedupe logic (Exa vs Apollo)
Apollo masks last name and has no LinkedIn URL, so the match key is:
- normalized first name
- + normalized role title
- + first letter and last letter of last name

Rule: **Exa wins.** If a person shows up in both, keep the Exa row (it has the full last name + LinkedIn URL) and drop the Apollo row. The matched Apollo row's Contact ID gets carried onto the kept Exa row so we keep the ID too.

Example: Exa has 5 contacts, Apollo has 3, and 2 overlap. Final sheet = Exa's 5 + Apollo's 1 unmatched = 6 rows.

Title normalization for the key: lowercase, strip punctuation, expand common abbreviations (CFO = Chief Financial Officer, VP = Vice President, Sr = Senior, etc.). If first name + last-name letters match but titles only partially match, do NOT auto-drop - keep both rows and flag them in a `review_flag` working column for manual check.

## Output
One CSV at `/Users/ahadh/Downloads/Ratio_finance_contacts_<batch>.csv` with EXACTLY these columns:

| Column | Exa rows | Apollo-only rows |
|---|---|---|
| First Name | yes | yes |
| Last Name | full | masked (e.g. "S....h") |
| Role / Title | yes | yes |
| Company Name | yes | yes |
| Linkedin profile URL | yes | empty |
| Company Linkedin Page URL | yes | yes (from org record) |
| Company Website URL | yes | yes |
| E-mail ID | empty | empty (no credits used) |
| Apollo Contact ID | filled if matched to an Apollo row, else empty | yes |
| Needs Review | `Y` ONLY when a contact was auto-kept unverified (no slug AND no domain obtainable); else empty | empty |

Plus a `_SUMMARY.csv`: per-company counts (Exa found / Apollo found / overlap / final).

## Process
1. Parse company sheet, normalize domains.
2. Fan out subagents in batches of 4-8 companies, each runs all Apollo + Exa passes, dumps raw JSON.
3. Exa company verification (see the guard above): for every Exa contact, EXACT-match the current-company LinkedIn slug to the target, and only when the slug is not exact, EXACT-match the web-search-resolved company domain (no Apollo credits) to the target. KEEP on either exact match; REJECT to the mismatch review file the moment a slug or domain is present and contradicts the target (never into the output sheet); if NEITHER a slug nor a domain can be obtained, keep the contact in the output sheet with `Needs Review` = `Y`.
4. One deterministic merge script does company-match guards, classification, dedupe, output. No LLM judgment in the merge.
5. Per-company audit pass: re-scan raw dumps for finance titles the merge dropped.
6. Exhaustiveness loop per company (see Coverage): re-sweep until a full pass adds zero new people. Per-company done/not-done tracked in the summary.

## Guards carried over from past runs
- Strict company matching on distinctive tokens (no single-shared-word matches; "Five Rivers Hospitality" is not "Five Rivers Cattle Feeding").
- Apollo follows parent domains (iff.com pulls all of IFF) - org-name fuzzy guard drops wrong-company rows and flags the company.
- Word-boundary regex on abbreviations (CCO must not match inside "aCCOuntant").
- Exa stale-role guard: keep only the person's primary current role; if Exa shows someone left, drop their stale Apollo row too.
- **Email-domain gate — applies the moment an email is attached (e.g. at enrichment; this pull itself leaves E-mail ID empty):** the email's domain must equal the row's Company Website URL domain, or reject the row. Extends "strict company matching" to the email itself — this is what stops a *Pat McGrath Cosmetics* row going out at `@dsanddurga.com`. If a sub-brand resolves to a known parent/holdco domain (e.g. First Aid Beauty→`pg.com`, Skylar→`starcobrands.com`), keep it with `Needs Review = Y` instead of sending blind.
- **Employment currency, not just presence:** LinkedIn/Apollo data lags, so the stale-role guard alone misses departures the source has not caught yet. Re-verify the current employer for any contact older than ~90 days before it enters a campaign, and parse "no longer here — contact X@…" auto-replies to swap in the named successor.
- `manual_adds.json` / `manual_removes.json` for overrides.

