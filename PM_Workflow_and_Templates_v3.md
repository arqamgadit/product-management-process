# PM Workflow and Templates (v3)

*Standardized product management workflow and spreadsheet templates, refined from PureVPN & PureDome product docs, Product Knowledgebase, Personas, Release Checklist, and Product Operating Playbook.*

## 1. Introduction

This document standardizes how Product Managers (Prod Mgrs), Engineering Partners (EPs), Designers, QA, and Project Managers take an initiative from problem framing to phased rollout and Knowledgebase updates.

Version 3 builds directly on v2 by folding in 16 additional source documents — including the **Product Knowledgebase**, **Personas & Segments**, **Release Checklist & Rollout Template**, **Product Operating Playbook**, and 12 newer PureDome/PureVPN feature specs (IAM, Admin Reporting, Device Posture Check, Roles Matrix, PureKeep integration, PureDome Free Tier, WordPress IP Allowlisting, Torrent Blocking, Central Dashboard, and Gateway licensing).

### Confirmed decisions preserved from v2

1. **Spreadsheet format for all templates:** Every stage lives in a spreadsheet. The **Stories Doc** is one spreadsheet per product or release; each key feature gets its own **Feature Spreadsheet** with tabs for Key Flows, Risks, Decision Log & Principles, and (when needed) Events & Logic Matrix.
2. **Stage 0 Opportunity Brief is optional:** Use it only for select initiatives — such as new offerings, strategic bets, or multi-option problems. Everything else starts at Stage 1 (Stories Doc).
3. **MoSCoW only for prioritisation:** Use `M / S / C / W` on the Stories Doc. Legacy priority columns (individual reviewer scores, averaged Phase scores, Beta Phases) are excluded.
4. **Decision Log replaces comments for decisions:** A decision only counts as made once it is recorded in the Decision Log. Sheet comments are strictly for questions and discussion.

### What is new in v3

- **Knowledgebase & Personas as the workflow foundation:** Every initiative pulls context from the Product Knowledgebase and Personas sheet at the start, and updates the Knowledgebase as a mandatory Pre-Release / Post-Release gate.
- **Persona tagging (`Kobe`, `Kobe+`, B2B roles):** Stories and Key Flows now carry a `Target Persona` column tied directly to the Personas sheet and Design Principles (e.g., Kobe effort score <= 1).
- **Risk timing clarified:** Value and Business Viability risks are checked *early* (before detailed flows, as seen in PureKeep and the Operating Playbook), while Usability and Technical Feasibility risks are checked against the Key Flows.
- **CRUD flow grouping & optional Logic/Events tab:** Admin-console and B2B features can group flows by `Create / Read / Update / Delete` and use the optional `4b Events & Matrix` tab for Mixpanel/Audit event tracking and multi-variable permutation or RBAC matrices.
- **Full Stage 5 Release Checklist & Phased Rollout Tracker:** Expanded from a legacy migration Q&A into the team's full Pre-Release, Post-Release, and Monitoring checklist plus the `1% -> 5% -> 20% -> 50% -> 75% -> 100%` HEART & Platform Health rollout tracker.
- **Operating cadence & governance:** Summarizes Quarter Planning, Release Planning, Sprint Planning, Product + Design Leader review gates, and Prod Mgr / EP / Project Manager roles from the Operating Playbook.

## 2. Source documents at a glance

All 20 shared files were inventoried: 4 were exact duplicates of Batch 1, and 16 were new documents spanning both consumer (PureVPN) and B2B (PureDome).

| Group | Document | Format & Scope | What it contributes to v3 |
| --- | --- | --- | --- |
| Foundation | **Product Knowledgebase** (23 tabs) | Spreadsheet: Overview, Product Types, Features, Apps vs Features, Feature Flows, Feature Docs, Design Principles, Personas, HEART/Product Metrics, Competitor Analysis | Single source of truth across depts; product-wide Design Principles; Pre/Post-Release KB update targets |
| Foundation | **Personas & Segments** (13 tabs) | Spreadsheet: 5-step Value Prop Design (Segments -> Customer Profiles -> Value Offerings -> Persona Summary -> Value Prop vs Personas) | Defines `Kobe` vs `Kobe+` and feature-to-persona mapping; establishes persona tagging |
| Operating Playbook | **How to: Quarter Planning & PM Playbook** (385 paras) | Word doc: Quarter/Release/Sprint planning, PM Quality Check, Roles (Prod Mgr/EP/PM), Discovery (4 risks), Design Collaboration & Governance, Mixpanel naming, In-App Feedback | Cadence, 4 discovery risks, Prod Mgr/EP/PM roles, Product+Design leader quality gates, small-batch release rules |
| Release & Rollout | **Release Checklist & Rollout Template** (3 tabs) | Spreadsheet: Release Checklist (PureVPN), Release Checklist (PureDome), Rollout Template (1%–100% HEART + Platform Health) | Full Stage 5 Release Checklist (with KB, InfoSec, Mixpanel Lexicon, In-App Feedback gates) + Phased Rollout Tracker |
| Batch 1 (Duplicates) | **[BL] Backlog**, **[FF] Feature Flows**, **[PX] Proxy**, **[TS] Troubleshooting** | 3 Spreadsheets + 1 Word doc (exact duplicates of Batch 1) | Core v1/v2 backbone: Stories Doc, Key Flows pipeline, Opportunity Brief, 4 Risks, Principles |
| PureDome Feature Specs | **Admin Reporting** (11 tabs) & **DPC / Contextual Access** (8 tabs) | Spreadsheets: Overview, Work Breakdown, Reports, CRUD UX flows, Design Feedback pipeline, Console Events Tracking, Risks, Design Principles | CRUD UX flows, full Design-to-Dev flow pipeline, Console/Mixpanel Event Tracking tab, Feature Principles |
| PureDome Feature Specs | **IAM Workflows**, **Center Button**, **Roles Matrix**, **Compliance Matrix** | Spreadsheets: State permutation tables, RBAC permission matrices, Premise & Principles, Certification comparison | Optional Logic/Permutation & RBAC Matrix tab (`4b`); conservative-default and priority-hierarchy principles |
| PureDome Feature Specs | **PureKeep Integration**, **Central Dashboard**, **Users per Gateway** | Spreadsheets: Context -> Key Info -> Key Decisions (Value/UX Risks) -> CRUD Flows; User Stories + Policy Conflict Principles; Option 1/2 scenarios | Confirms checking Value/UX Risks before flows; Policy Conflict principles; scenario-based scoping |
| Opportunity & Problem Briefs | **WP IP Allowlisting**, **PureDome Free Tier**, **Torrent Blocking** | Word docs: Motivation/Context, Personas, Competitor tables, Option 1–4 analysis with Pros/Cons, Research/Interview questions, Acceptance Criteria | Enriches Stage 0 Opportunity Brief with Options Pros/Cons and Research/Interview Questions |

## 3. Workflow overview

The workflow is bracketed by the **Product Knowledgebase** and **Personas** (read at the start, updated at release) and runs through six stages (Stage 0 optional, Stages 1–5 standard).

| Stage | Name | Template Tab | Owner(s) | Done when |
| --- | --- | --- | --- | --- |
| Foundation | **Context & Source of Truth** | Product Knowledgebase + Personas | Prod Mgr, Design, PMktg | Existing platform parity, personas, competitor context, and product-wide principles reviewed |
| 0 (optional) | **Frame the opportunity** | `0 Opportunity Brief (opt)` | Prod Mgr (+ EP, Design) | Goals, non-goals, target persona, lead metric, options (Pros/Cons), and research questions captured |
| 1 | **Overall stories** | `1 Stories Doc` | Prod Mgr | Stories grouped by Value Offering, tagged by Persona, prioritised with MoSCoW (`M/S/C/W`); key features picked |
| 2 | **Key flows per key feature** | `2 Feature - Key Flows` | Prod Mgr + Design | All flows (happy path, CRUD, errors, edge cases) mapped; reconsideration flagged; Miro/Figma linked |
| 3 | **Solve the four risks** | `3 Feature - Risks` | Prod Mgr + EP + Design | Value & Viability validated early; Usability & Technical Feasibility resolved against flows; open risks tied to feedback form |
| 4 | **Key decisions & Principles** | `4 Feature - Decisions` (+ opt `4b`) | Prod Mgr (+ EP, Design) | Every settled decision logged; feature principles recorded alongside inherited product principles; events/matrices specified if needed |
| 5 | **Release, Rollout & KB Update** | `5 Release Checklist` + `6 Rollout & Health` | Prod Mgr, QA, EP, PM, Support, PMktg | Pre-release gates passed (QA, InfoSec, Demo, KB, Mixpanel Lexicon), phased rollout (`1%->100%`) healthy, Post-release & Monitoring complete |

### Standard statuses

- **Story Status (`1 Stories Doc`):** `Pending`, `Doing`, `Done`, `Removed`, `NA`, `Can't do`, `Dropped`
- **Risk Status (`3 Feature - Risks`):** `Open`, `In Progress`, `Resolved`, `Accepted`
- **Decision Status (`4 Feature - Decisions`):** `Open`, `Decided`, `Revisit`
- **Release Checklist Status (`5 Release Checklist`):** `Pending`, `In Progress`, `Done`, `Monitoring`, `NA`

## 4. Operating cadence, roles, and governance

From the Product Operating Playbook (*How to: quarter planning?*), the templates operate inside a predictable delivery cadence and clear partnership across Product, Engineering, Design, and Project Management:

| Role | Primary responsibility | Key workflow touchpoints |
| --- | --- | --- |
| **Product Manager (Prod Mgr)** | Connects North Star metric to lead metrics the squad can move; owns problem discovery, ROI (Impact/Effort), specs, release quality, and post-release metric movement | Owns Stages 0–4, Product KB Feature Info, Mixpanel Lexicon, Release QA review, In-App Feedback, Rollout Monitoring |
| **Engineering Partner (EP)** | Translates business priority into technical architecture and buildable solutions; bounces ideas against customer insights; owns technical feasibility and build quality | Co-owns Stage 0/3 Technical Feasibility, grooming/ETAs, InfoSec alignment, sprint/release execution |
| **Project Manager (PM)** | Builds the roadmap and release schedule with dependencies and capacity; unblocks day-to-day execution; runs Monday expected-vs-actual sprint checks | Initiates Quarter Planning (1.5 months ahead), Capacity Planning, `#release-notifications`, contractor offloading |
| **Product Designer** | Owns flows, prototypes, native platform alignment, visual/UX polish, and design-system adherence | Co-owns Stage 2 Key Flows, Usability Risk checks, Miro/Figma flows, Product KB Feature Flows update |

### Cadence & quality gates

1. **Quarter Planning (starts 1.5 months ahead):** Project Manager compiles carry-overs and capacity; Prod Mgr audits key journey metrics to spot deviations ("opportunities"), builds an Opportunity Solution Tree, and prioritises the quarter list; PM + Designer estimate design effort; EP + Dev provide high-level ETAs.
2. **Release Planning (fixed release weeks, small batches):** Never slip a platform's release week lightly — prefer cutting unready branches, dark-launching (hiding unfinished features), or shipping with known carry-forward issues. Share scope early with **InfoSec** and **Product Marketing**. Complete the previous release's rollout before starting the next.
3. **Sprint Planning & Rescue Rule:** Every Monday morning, review expected vs. actual sprint completion. If behind by `<= 3 days`, rally the team; if `> 3 days`, borrow capacity, trim scope without hurting user value, or offload to contractors.
4. **Product + Design Leader Quality Gates:** Senior Product and Design leaders review together at three explicit touchpoints — **early builds**, **QA-week demos** (feedback classified as Must-Have vs. Not-Must-Have in the Internal Release Feedback sheet), and **pre-release QA signoff**. Either leader can block a public release if execution quality falls short.

## 5. Stage-by-stage detail

### Foundation: Product Knowledgebase & Personas

Before opening a new template, check two living sources of truth:

- **Product Knowledgebase (`Features`, `Apps vs Features - Detailed`, `Feature Flows`, `Feature Docs`, `Design Principles`):** Confirm whether the feature already exists on other platforms, what its current status is (`live / beta / deprecated / planned`), and which product-wide Design Principles apply (e.g., *Kobe effort score <= 1*, *no disconnect without consent*, *native platform components*, *consistent information hierarchy across platforms*).
- **Personas (`Persona Summary`, `Value Proposition vs Personas`):** Identify the primary persona(s). For **PureVPN**, tag `Kobe` (everyday user: laptop + phone, streaming/unblocking/basic privacy, max effort score 1) or `Kobe+` (power user: split tunneling, multiport, advanced controls, effort score >= 1). For **PureDome**, tag the B2B role/ICP (`Admin`, `Sub-Admin`, `Member`, `Billing`, `Compliance Officer`, `Security Analyst`, or specific ICP such as `Marketing Agency w/o IT`).

### Stage 0: Frame the opportunity (optional)

Use `0 Opportunity Brief (opt)` for new offerings, pricing/packaging tiers (e.g., PureDome Free Tier), or strategic build-vs-partner decisions (e.g., WordPress IP Allowlisting).

- **0.1 Why: Goals & Boundaries:** State each customer or business goal alongside explicit non-goals (*What we don't want to do*), Target Persona/Segment, and the Lead Metric / HEART metric it aims to move.
- **0.2 Options, Pros/Cons & What/How:** Compare concrete approaches (`Option 1`, `Option 2`, `Option 3` — build, partner, lightweight MVP) with Pros/Cons and open questions assigned to owners.
- **0.3 Research & Interview Questions (optional):** Capture customer discovery questions to validate Value Risk before committing design/engineering capacity.

### Stage 1: Overall stories

Use `1 Stories Doc` (one spreadsheet per product or release).

- Group rows by **Value Offering (Component)** and tag each row with **Target Persona**.
- Prioritise strictly with **MoSCoW (`M / S / C / W`)**. Do not add reviewer score columns or Phase/Beta Phase columns.
- Write acceptance criteria or sub-stories in `Sub-stories / Acceptance Criteria` (e.g., *When X happens, then Y*).
- Keep `Links / discussion` for reference links, todos, and open questions only — never final decisions.
- Pick the **key features** (typically `M` and complex `S` items) that need their own Feature Spreadsheet in Stages 2–4.

### Stage 2: Key flows per key feature

Create one **Feature Spreadsheet** per key feature with tabs `2 Feature - Key Flows`, `3 Feature - Risks`, `4 Feature - Decisions`, and optionally `4b Events & Matrix (opt)`.

- List every user flow — happy paths, error states, empty/zero states, and edge cases.
- For B2B / admin-console features (Admin Reporting, DPC, PureKeep, Roles), populate **CRUD / Flow Group** (`Create`, `Read`, `Update`, `Delete`, `Core`, `Edge Case`) so nothing is missed.
- Flag `Exists on other platforms?` and `Needs reconsideration?` (`Y` means do not blindly copy another platform — discuss and log the decision).
- Track delivery status directly on the flow rows through the unified pipeline: `In Design` -> `Design Feedback` -> `In Prototype` -> `UI Ready for Feedback` -> `UI Finalized` -> `For validation` -> `Validated` -> `Ready for Dev` -> `In UAT`.
- Link the Miro flow board and/or Figma file per row.

### Stage 3: Solve the four risks

Use `3 Feature - Risks` to track Marty Cagan's four discovery risks explicitly adopted in the Operating Playbook:

1. **Value Risk:** Does the user need this? What % of users? How much better than today? *(Check early — in Stage 0/1 or before detailed flows!)*
2. **Business Viability Risk:** Does it comply with our policies, privacy promises, pricing, and cost to serve? *(Check early alongside Value Risk!)*
3. **Usability (UX) Risk:** Can the target persona understand and complete it within their effort-score budget (e.g., Kobe <= 1)? Could they misuse it? *(Check against Key Flows and prototypes!)*
4. **Technical Feasibility Risk:** Can we build, scale, and integrate it across platforms? What infra/team dependencies exist? *(Check with EP against Key Flows!)*

> **Tip from the Release Checklist:** Any Value or Usability risk that remains partially unvalidated at release time should be turned into 1–2 targeted questions in the **In-App Feedback Form** during Stage 5.

### Stage 4: Key decisions, Principles & optional Events/Matrix

Use `4 Feature - Decisions` as the single authoritative record of product decisions:

- **4.1 Decision Log:** Every resolved question gets a row (`D-1`, `D-2`, ...) with `Date`, `Decision`, `Context / question`, `Options considered`, `Rationale`, `Decided by`, `Affects (flow / story #)`, and `Status`. If a decision is reached in Slack, a meeting, or a sheet comment, copy it into the Decision Log.
- **4.2 Design & Feature Principles:** Reference the inherited **Product-wide Principles** from the Knowledgebase, then add feature-specific principles (e.g., *"Gateway > Dedicated IP > Shared Network priority"*, *"Take conservative action on policy conflicts"*, *"Put signs at the start of the street if there are potholes ahead"*).
- **Optional `4b Events & Matrix (opt)`:** Add when a feature requires either **Analytics / Audit Event Tracking** (`Event Type`, `Event Name`, `Trigger / Description`, `Audit Log Copy`, `Mixpanel Lexicon Updated?`) so Mixpanel events are defined before dev handoff, or a **State Permutation / RBAC Roles Matrix** for multi-variable states or role permissions.

### Stage 5: Handover, Release Checklist & Phased Rollout

Stage 5 bridges engineering completion to a safe, measured public rollout and keeps the Knowledgebase fresh:

- **`5 Release Checklist`:** Run through three phases — **Pre-Release** (QA bug report & test-run review, PM executes changelog flows, InfoSec signoff, Product+Design demo, Support/Sales/PMktg demo, Release Notes, Help/FAQ articles, Internal KB & Support training, **Product Knowledgebase updates** for Feature Info & Feature Flows, Mixpanel Lexicon update, Privacy Policy check, In-App Feedback form), **Post-Release** (Beta/Prod rollout start, Help/Release Notes/Blogs live, Beta & Ideas Forum notifications, Analytics dashboards live, **Product KB Persona vs Feature mapping**), and **Monitoring** (Core Product Metrics, Crashes, Support feedback, In-App Feedback & DO rating, Store reviews, Adoption).
- **`6 Rollout & Health`:** Track phased rollout across `Baseline`, `1%`, `5%`, `20%`, `50%`, `75%`, and `100%` against **Happiness Metrics** (`DO:yes vs DO:no` overall and changelog-specific), **Adoption**, **Effectiveness**, **Efficiency**, **Errors**, and **Platform Health** (`UTC`, `TTC`, `UTB`, `Crashes`), plus the release **Changelog (with Jira links)**. When old and new app versions co-exist, also complete **Section 6.2 Co-existence / Migration Rollout Q&A**.

## 6. Templates summary

All nine tabs live in `PM_Templates_v3.xlsx`, pre-formatted in landscape with dropdown validations, helper hints, and fit-to-1-page-wide print setup.

| Tab in PM_Templates_v3.xlsx | Stage | When to copy / use | Key columns / sections |
| --- | --- | --- | --- |
| `How to use` | Overview | Reference at front of workbook | Stage map, Knowledgebase/Personas foundation, 4 confirmed decisions |
| `0 Opportunity Brief (opt)` | Stage 0 (optional) | New offerings, tiers, or build-vs-partner bets | 0.1 Why/Goals/Non-goals/Persona/Lead Metric; 0.2 Options & Pros/Cons; 0.3 Research Questions |
| `1 Stories Doc` | Stage 1 | One per product or release | ID, Value Offering, Target Persona, Story, Initiated by, Objective/Metric, Exists?, MoSCoW (`M/S/C/W`), Platforms, Team/Dependency, Status, Acceptance Criteria, Links/discussion |
| `2 Feature - Key Flows` | Stage 2 | Tab 1 of each Feature Spreadsheet | #, CRUD/Group, Target Persona, Flow, Exists elsewhere?, Reconsider?, Phase, Finalize by, Design-to-UAT pipeline (9 cols), Miro/Figma link, Notes |
| `3 Feature - Risks` | Stage 3 | Tab 2 of each Feature Spreadsheet | Risk type (`Value / Business Viability / Usability (UX) / Technical Feasibility`), Timing, Risk, Mitigation/Hypothesis, Actions/Findings & Evidence, Owner, Status |
| `4 Feature - Decisions` | Stage 4 | Tab 3 of each Feature Spreadsheet | 4.1 Decision Log (`#`, Date, Decision, Context, Options, Rationale, Decided by, Affects, Status); 4.2 Inherited & Feature Principles |
| `4b Events & Matrix (opt)` | Stage 4 (optional) | Tab 4 when feature has analytics, RBAC, or complex states | 4b.1 Event Tracking & Audit Log (Mixpanel Lexicon ready); 4b.2 State Permutation / Roles Matrix |
| `5 Release Checklist` | Stage 5 | One per release | #, Phase (`Pre-Release / Post-Release / Monitoring`), Action to Take, Owner, Collaborators, Where / Link, Status, Notes (28 standard items incl. KB & InfoSec gates) |
| `6 Rollout & Health` | Stage 5 | One per release | 6.1 Phased Rollout Tracker (`Baseline`, `1%`, `5%`, `20%`, `50%`, `75%`, `100%` across HEART + UTC/TTC/UTB/Crashes + Changelog); 6.2 Co-existence / Migration Q&A |

## 7. Decisions made & remaining minor questions

### Decisions locked in (v2 + resolved by new docs in v3)

- **Format:** Spreadsheets for all templates; one Feature Spreadsheet per key feature.
- **Stage 0:** Optional, for select initiatives.
- **Prioritisation:** MoSCoW only (`M / S / C / W`) on Stories Doc.
- **Decisions:** Decision Log is the standard record; comments are for discussion only.
- **Personas (resolved in v3):** Stories and Key Flows include `Target Persona` (`Kobe`, `Kobe+`, or PureDome roles/ICPs), tied to the Personas sheet and Design Principles.
- **Risk vs. Flow ordering (resolved in v3):** Value and Business Viability risks are checked early (before detailed flows); Usability and Technical Feasibility risks are checked against the Key Flows.
- **Knowledgebase integration (resolved in v3):** Read as input at Stage 0/1; updated as mandatory Pre/Post-Release gates in Stage 5.

### Remaining minor questions for Arqam

1. **`Phase` column on Key Flows (`2 Feature - Key Flows`):** Still kept as a release/sequence tag (e.g., Phase 1 vs. Phase 2) rather than a priority score. Should we keep it or remove it?
2. **Product-specific Release Checklists:** PureVPN and PureDome have slightly different checklists (e.g., PureVPN includes Beta community Slack/Discord & Store reviews; PureDome includes Sales demo & `feedback.puredome.com`). In v3 we unified them into one `5 Release Checklist` tab with `NA` status for non-applicable rows — do you prefer one unified checklist or separate PureVPN / PureDome checklist tabs?
3. **Grey-shaded rows in legacy `[FF]` Mobile/TV:** In the older Feature Flows sheet, some flows (e.g., Apple Watch, Appearance, Auto Connect) were shaded grey. Should we explicitly retire color-coding in favor of the `Status` / `MoSCoW` columns?
