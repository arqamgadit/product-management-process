# Product Management Workflow and Templates

*How a Product Manager takes a feature from overall stories to release, using the spreadsheet templates in* `PM_Templates_v7.xlsx`*.*

## The Broader Process: Quarterly Planning and Development

The five feature steps sit inside two wider processes. **Quarterly planning** (Quarterly Planning - Draft 4) decides which initiatives go ahead. The **development process** (Development Process - Draft 2) then takes each release from feature grooming through development, QA, release, and rollout. The feature workflow in this document is the Product Manager's feature work inside the development process's **Phase 0: Feature Grooming**, which comes before engineering starts building.

| Order | Process | What Happens There | Where the Feature Workflow Fits | Spreadsheet Tab |
| --- | --- | --- | --- | --- |
| 1 | **Quarterly planning** | Three phases, beginning 30 days before the next quarter. It ends with green-lit initiatives, resource allocations, and release plans. | Comes before the feature work. It selects the green-lit initiatives that the feature work covers. | `Quarterly Planning` |
| 2 | **Development process, Phase 0: Feature Grooming** | Figure out what to build and get all necessary clarifications and relevant artefacts. Gate 3 (Head of Product + Head of Design) finalizes the solution, flow, and scope of work. Engineering begins execution only after Bizsec approves the proposed solution. | **This is where the five feature steps happen.** Optional Step 0 (Opportunity Brief), then Steps 1 to 5, including the detailed journeys in Miro and the principles check, are done here, before handover to engineering. | `Development Process` |
| 3 | **Development process, Phases 1 and 2** | Development, then Dev & QA week 1. | Engineering builds the feature from the Feature Spreadsheet, the Miro journeys, and the Jira tasks. | `Development Process` |
| 4 | **Development process, Phase 3: Dev & QA, Checklist, Release** | Preparing release and final touches. The PM decides whether the build can be released. Gate 4: Head of Product + Head of Design. | Step 6: complete `6 Release Checklist`. | `6 Release Checklist` |
| 5 | **Development process, Phase 4: Release & Rollout** | Post-release monitoring and incremental roll-out. | Step 7: track phased rollout and health on `7 Rollout & Health`. | `7 Rollout & Health` |

*Naming note:* the development process's **Phase 0: Feature Grooming** is not the same as **optional Step 0 (Opportunity Brief)**. Phase 0: Feature Grooming is the grooming phase of a release. Optional Step 0 is a brief used only for some initiatives.

### Quarterly Planning (Quarterly Planning - Draft 4)

- **Timing:** Quarter planning begins 30 days before the next quarter (shown in June, ahead of Q3 in July). A weekly cadence for OKR check-in runs throughout the quarter. PMO would be responsible for orchestrating this cadence.
- **Phase 1: Business, Process and People:** Figure out what where we are headed & where do we want to reach. The footnote covers processes and tools, people and culture, and business health (revenue numbers, product capabilities, customer happiness).
  - Consolidated progress: Actual + Projected goals for People & Culture + new goals for the coming quarter (PMO + HR).
  - Consolidated progress: Actual vs Projected performance on business metrics and share guidance for the next quarter (FINANCE + BU HEADS).
  - Product leaders work with functional leaders to suggest top-down targets to chase for each team. CEO to review recommendations and produce finalized memo to share with leadership (C-SUITE + PRODUCT LEADER + ALL HEADS).
  - **Gate 1, Head of Product:** Convert target to "potential" strategic directions for each squad. Each BU Head to create their own memos and share with their teams (WITHIN BU: HEAD OF PRODUCT + HEAD OF ENG + HEAD OF ACQ).
- **Phase 2: Course correction:** Identifying what all options do we have and what's needed to execute our strategy. Three execution planning streams run in parallel:
  - **Product stream:** Work internally to identify initiatives against defined direction. Conduct opportunity sizing, and identify bottom up suggestions (SQUAD LEADER). **Gate 2, Head of Product:** Review working of each squad and compile proposal for initiatives to green light, as well as sort resource allocation (Invitation for functional leaders or anyone else to join if they want to and contribute) (HEAD OF PRODUCT). Deep-dive to create people needs, dependencies and release plans for shortlisted initiatives (ALL SQUADS).
  - **Engineering stream:** Share directions for each of their long concern (LC) teams (HEAD OF ENGINEERING). Based on set direction, identify areas to work and share bottom up plan (LC LEADS). Review the plan of all LCs. Compile proposal for which initiatives to green light & allocate resources each LC (HEAD OF ENGINEERING).
  - **Marketing stream:** Share directions for each of their marketing teams (incl. performance, brand, organic, etc.) (HEAD OF ACQUISITION). Based on set direction, identify areas to work and share bottom up plan. Including budgets, resources, product features required, etc. (MARKETING TEAM LEADS). Review the plan of all marketing teams. Compile proposal for which initiatives to green light & allocate resources each team (HEAD OF ACQUISITION).
  - **Streams consolidate here:** Create proposal covering business goals, strategic directions, initiatives and resource allocation between all squads (BU LEADERSHIP TEAM). Share proposal with C-Suite, and functional leaders of Product, Acquisition and Design functional leaders (BU LEADERSHIP TEAM). **Gate J:** Review each team's plan and normalize where required. Finalize targets, initiatives and resource allocations for each BU (C-SUITE).
- **Phase 3: Time to execute:** Convert shortlisted items into execution plans & wrap up related housekeeping tasks.
  - Create release plans for all green-lit initiatives and resource allocations (ALL SQUAD LEADERS + PROJECT MANAGERS).
  - **Gate E:** Update content calendar with release plan for collaboration between Product, Product Marketing, Brand and Acquisition (PROD MKT LEADER + BRAND LEADER + HEAD OF ACQUISITION).
  - Cascade their goals from the shared release plan (BRAND + PROD MARKETING).
  - **Gate J:** Finalize details and update OKR information in OKR sheet (PMO).
- **Link to the feature workflow:** The green-lit initiatives and their release plans are the starting point for the feature work. For some initiatives, the optional Step 0 Opportunity Brief frames the opportunity. Step 1 then writes the overall stories for the product or release.

### Development Process (Development Process - Draft 2)

The development process runs over Week 0 to Week 5 in five overlapping phases: 0 Feature grooming, 1 Development, 2 Dev & QA, 3 QA, Checklist, Release, and 4 Monitor and roll-out.

- **Phase 0: Feature Grooming.** Figure out what to build and get all necessary clarifications and relevant artefacts.
  1. Share business context, the problem, desired features and task details (PM).
  2. Create a technical flow based off the user experience to calculate the outcome (ENGINEERING PARTNER).
  3. Work together with the PM & Design team to create a better journey based on UX (EP + PM + DESIGN).
  4. Vet and finalize the solution, flow, and the scope of work (EP + PM). **Gate 3: Head of Product + Head of Design.**
  5. Supplementary material (Miro/ Figma etc.) to be attached to Jira tasks (PMO).
  6. Consume all the details and create a relevant tickets for their team (QA).
  7. Allocate tickets to each developer. Devs will in parallel also create their own tickets (EP + ENG TEAM).
  8. Groom 1-week tasks only if available capacity is fill (EP + PM + PMO).
  9. Decide the metrics for the the feature/ task, to be monitored by QA after the release cycle (EP + PM).
  10. Get an advance notification for the upcoming release in order to plan accordingly (DEVOPS + BIZSEC).
  11. Issues which can be mitigated will be picked, which are highlighted in the last sprint review (PM + PMO).
  12. Review issues highlighted by the care team and plan fixes (PM + PMO).
  13. Share the proposed solution with the Bizsec team. Post approval, engineering team will begin execution (EP).
- **Phase 1: Development.** Start building and moving closer to the finish line. Dev teams begin development, push changes to Bitbucket daily, link dev tickets to Bitbucket, follow Gitflow, and create pull requests for every merge to the dev branch. DEP + SEP + BIZSEC review pull requests. QA writes use cases and automates test cases. The team holds daily standups, with the PM joining to provide support and clarity, and grooms Week 2 tasks. QA, PM, and the dev team release an internal testing build and share a video of crucial features. By the end of the first week, all code should be pushed to the dev branch. Sonar and Dependency check run on the dev branch, and a commit with vulnerabilities is reverted for the dev to fix. QA links test cases to tickets, and the Head of QA reviews them. A P1 hotfix can be handled this week.
- **Phase 2: Dev & QA week 1.** Start testing bigger pieces and working on the overall finesse. QA tests week 1 dev tasks and shares feedback while dev teams develop week 2 tasks. Grooming with the PM happens if required. QA creates bugs, creates test cases for week 2 tasks, and calls a session with the EP for clarity. By the end of the second week, all code should be pushed to the dev branch, and the Head of QA reviews all test cases. Feedback from week one internal build testing and fixes from the last release are picked up, and a mid-high priority (P1) hotfix can be handled.
- **Phase 3: Dev & QA, Checklist, Release.** Preparing release and final touches. Dev teams fix the bugs reported from week 1. QA tests week 2 dev work, verifies the fixed bugs, and performs regression testing manually and automatically. QA shares the QA report of the open bugs, sonar, and code coverage with the PM, and the PM decides whether the build can be released (in case of SDK, QA decides). **Gate 4: Head of Product + Head of Design.** This phase includes the release checklist, which is Step 6 (`6 Release Checklist`).
- **Phase 4: Release & Rollout.** Post-release monitoring and incremental roll-out. Every release is rolled out incrementally, and relevant metrics are monitored in case of anomalies. PM + PMO + EP + QA decide whether the build should be sent to customers or reverted in case of any issues or for critical assets (SDK). PM + EP review together what was expected and what was done. This phase matches Step 7 (`7 Rollout & Health`).

### How the Feature Steps Connect to Feature Grooming

1. **Start from the green-lit initiatives.** Quarterly planning selects the initiatives and sets their release plans. The feature work starts from there, with optional Step 0 (Opportunity Brief) only for some initiatives.
2. **Do the five feature steps in Phase 0: Feature Grooming.** The PM shares the business context, the problem, desired features and task details (item 1 of Phase 0). The five steps are how the PM works this out: Step 1 overall stories, Step 2 key flows, Step 3 four risks, Step 4 decisions and principles, and Step 5 detailed journeys in Miro. The Engineering Partner creates a technical flow based off the user experience, and the EP, PM, and Design team work together to create a better journey based on UX (items 2 and 3), which the detailed journeys in Miro support.
3. **Check the principles, then go to Gate 3.** After the detailed journeys, check the feature's key flows, decisions, and detailed journeys against the product-wide product principles and design principles (4.4 on `4 Decisions & Principles`). At **Gate 3**, the Head of Product + Head of Design vet and finalize the solution, flow, and the scope of work.
4. **Attach the supplementary material to Jira.** PMO attaches the supplementary material (Miro/ Figma etc.) to the Jira tasks, including the detailed journeys linked from `Design / Miro Link` on `2 Key Flows`.
5. **Get Bizsec approval before engineering begins.** The EP shares the proposed solution with the Bizsec team. Post approval, the engineering team begins execution (Phase 1).
6. **Release and roll out.** Phase 3 includes the release checklist (Step 6, `6 Release Checklist`), and Phase 4 is the incremental rollout and monitoring (Step 7, `7 Rollout & Health`).

---

## 1. The Five Steps

Every key feature goes through five steps, in this order:

1. **Write the overall stories.** Capture all user stories for the product or release in one `1 Stories Doc` and prioritise them with MoSCoW (Must, Should, Could, Won't).
2. **Write all key flows for each key feature.** For every key feature, list every user flow (happy paths, errors, empty states, and edge cases) on `2 Key Flows`.
3. **Work through the four risks for that same feature.** Once its key flows are listed, check the four product risks from Silicon Valley Product Group (SVPG) on `3 Four Risks`: **Usability**, **Value**, **Business Viability**, and **Technical Feasibility**.
4. **Record the key decisions and principles in the same spreadsheet.** Log every settled decision on `4 Decisions & Principles`, so nothing is lost in comments or chat. On the same tab, list the product-wide product principles and design principles that the feature inherits, plus any feature-specific principles it defines. No feature can violate the product-wide principles.
5. **Define the detailed journeys in Miro.** For the same feature, draw a detailed journey for each key flow in Miro: a flowchart of how the interaction unfolds between the user and the app, including what the system does. Then put the link to each flow's journey in the `Design / Miro Link` column on `2 Key Flows`. Do this before handing the feature over to engineering.

### What comes before and after

- **Before the feature work:** Quarterly planning selects the green-lit initiatives and sets their release plans. The five feature steps then happen in the development process's Phase 0: Feature Grooming. See "The Broader Process" above.
- **Before you start:** Check the **Product Knowledgebase** (what already exists on each platform, and the product-wide product principles and design principles) and the **Personas** (who you are designing for). The product as a whole has a defined set of product principles and design principles, and no feature can violate them. See the Appendix.
- **Optional Step 0:** Use an **Opportunity Brief** only for some initiatives, such as new offerings, new pricing tiers, or build-versus-partner bets. Everything else starts at Step 1.
- **After Step 5:** Once the detailed journeys are done, check the feature's key flows, decisions, and detailed journeys against the product-wide product principles and design principles. Then hand the feature over to engineering, clear the release with `6 Release Checklist`, and track the launch from 1% to 100% on `7 Rollout & Health`.

### Four Ground Rules

> **1. All templates are spreadsheets.** Keep one **Stories Doc** per product or release, and one **Feature Spreadsheet** per key feature. A Feature Spreadsheet holds the tabs `2 Key Flows`, `3 Four Risks`, and `4 Decisions & Principles`, plus the optional tab `Optional Events & Matrix` when needed. The detailed journeys in Step 5 are flowcharts drawn in Miro, not in a spreadsheet. Each journey is linked from the `Design / Miro Link` column on `2 Key Flows`, so the spreadsheet stays the record of where every journey lives.
> **2. Step 0 (Opportunity Brief) is optional.** Use it only for some initiatives. Start normal feature work at Step 1.
> **3. Prioritise with MoSCoW only.** Tag stories as Must (`M`), Should (`S`), Could (`C`), or Won't (`W`). Do not add other priority columns.
> **4. Record decisions in the Decision Log, not in comments.** A decision only counts as made once it is written in the Decision Log. Use spreadsheet comments, and comments on the Miro journeys, only for questions and discussion.

### Where Each Step Lives

All templates are tabs in `PM_Templates_v7.xlsx`. The tabs `Quarterly Planning` and `Development Process` record the broader process around the feature work. Make one copy of this workbook for each product or release, and fill in `1 Stories Doc` there. For each key feature, make a separate copy and name the file after that feature. In the feature's copy, fill in `2 Key Flows`, `3 Four Risks`, and `4 Decisions & Principles`. Those three tabs are that feature's Feature Spreadsheet.

| Step | What You Do | Spreadsheet Tab | Done When |
| --- | --- | --- | --- |
| **0 (Optional)** | Frame the opportunity | `0 Opportunity Brief (Opt)` | Goals, non-goals, target persona, lead metric, and chosen option are agreed |
| **1** | Write the overall stories | `1 Stories Doc` | Every story has a MoSCoW priority, and the key features are picked |
| **2** | Write all key flows for a key feature | `2 Key Flows` (in that feature's Feature Spreadsheet) | Every flow is listed, with its delivery stage |
| **3** | Work through the four risks for that feature | `3 Four Risks` (same Feature Spreadsheet) | All four risks are checked, and each major risk is resolved or accepted with evidence |
| **4** | Record key decisions and principles | `4 Decisions & Principles` (same Feature Spreadsheet) | Every settled decision is in the Decision Log, and the inherited and feature-specific product principles and design principles are written down |
| **5** | Define the detailed journeys in Miro for that feature | Miro, linked from `Design / Miro Link` on `2 Key Flows` (same Feature Spreadsheet) | Every key flow has a detailed journey in Miro, linked from its row on `2 Key Flows`, and the key flows, decisions, and detailed journeys are checked against the product-wide principles, before the feature goes to engineering |
| **Optional extra** | Define analytics events or a logic / roles table, if the feature needs them | `Optional Events & Matrix` (same Feature Spreadsheet) | Engineering has the event names and permission or state behaviour before building |
| **6 (Release)** | Complete the release checklist | `6 Release Checklist` | All applicable Pre-Release gates are signed off, including the check that the release's features do not violate the product-wide principles |
| **7 (Rollout)** | Track phased rollout and health | `7 Rollout & Health` | Rollout reaches 100% with healthy metrics |

---

## 2. Step-by-Step Guide

### Step 0 (Optional): Frame the Opportunity

- **Tab:** `0 Opportunity Brief (Opt)`
- **Skip it** for routine features and start at Step 1. Use it for new offerings, pricing or packaging tiers (such as PureDome Free Tier), or build-versus-partner decisions (such as WordPress IP Allowlisting).
- **Fill in:**
  - **0.1 Goals, Boundaries & Target Persona:** customer or business goals, explicit non-goals, target persona, and the lead metric or HEART metric (Happiness, Engagement, Adoption, Retention, Task Success) you want to move.
  - **0.2 Options, Pros/Cons & Approach:** the approaches under consideration, with pros, cons, and open questions with owners.
  - **0.3 Discovery Research Questions (optional):** neutral customer questions to learn whether users need the idea.
- **Done when:** stakeholders agree on the goal, non-goals, chosen option, and target metric.

### Step 1: Write the Overall Stories

- **Tab:** `1 Stories Doc` (one per product or release). **Owner:** Product Manager.
- **Do this:**
  1. List every user story, grouped by Value Offering (for example, `Account Login` or `Device Posture Check`).
  2. Tag each story with its Target Persona and write it as *As a [persona], I want [action] so that [outcome]*.
  3. Give each story a **MoSCoW** priority (`M` / `S` / `C` / `W`).
  4. Fill in the rest of the row: who initiated it, the objective or lead metric, whether it already exists (`Y` / `N` / `?`), platforms, team or dependencies, status, and acceptance criteria (*When X happens, then Y*).
  5. Pick the key features (usually `M` items and complex `S` items). Each key feature gets its own Feature Spreadsheet for Steps 2 to 4, and its detailed journeys in Miro in Step 5.
- **Keep decisions out of the Links & Discussion column.** Use it for links, to-dos, and open questions only.
- **Done when:** every story has a MoSCoW priority and clear acceptance criteria, and the key features are identified.

### Step 2: Write All Key Flows for Each Key Feature

- **Tab:** `2 Key Flows` in the feature's Feature Spreadsheet. **Owners:** Product Manager and Product Designer.
- **Do this:**
  1. Create the Feature Spreadsheet for the key feature.
  2. List every user flow for the feature, one per row: happy paths, error states, empty states, and edge cases.
  3. Group each flow by **CRUD / Flow Group**: Create, Read, Update, Delete, Core, or Edge Case. This is especially useful for B2B admin consoles, so no action is missed.
  4. Tag each flow with its Target Persona, and note whether it already exists on another platform (`Y` / `N`).
  5. Mark **Needs Reconsideration?** as `Y` when a flow copied from another platform should be discussed rather than copied blindly, and log the outcome in the Decision Log.
  6. Add the Miro or Figma design link in `Design / Miro Link` (in Step 5, this column holds the link to the flow's detailed journey), and keep **Delivery Stage** and **Stage Status** up to date as the flow moves from design to User Acceptance Testing (UAT). The stages, in order, are: In Design, Design Feedback, In Prototype, UI Ready for Feedback, UI Finalized, For Validation, Validated, Ready for Dev, In UAT.
  7. Use `Phase` and `Finalize By` if you want to record a sequence or a target date.
- **Done when:** every flow is listed, flows needing reconsideration are flagged, and each flow shows its current delivery stage.

### Step 3: Work Through the Four Risks

- **Tab:** `3 Four Risks` in the same Feature Spreadsheet. Start this step **after** the key flows are listed in Step 2.
- **Do this:** work through all four risks for the feature, using its key flows and prototypes to see where each risk shows up. The tab starts with one row per risk:

| Risk | Question to Answer | Who Checks It |
| --- | --- | --- |
| **Usability (UX)** | Can the target persona complete the flows easily, and could they misuse them? | Designer and Product Manager |
| **Value** | Does the target persona genuinely need this? What share of users, and how much better is it than today? | Product Manager |
| **Business Viability** | Does it fit our privacy promises, Information Security policies, pricing, and cost to serve? | Product Manager |
| **Technical Feasibility** | Can we build, scale, and maintain it across platforms? What infrastructure or team dependencies exist? | Engineering Partner |

- **For each risk, record:** the mitigation or validation plan; the findings and evidence (Mixpanel data, support tickets, prototype tests, technical spikes); the owner; and the status (`Open`, `In Progress`, `Resolved`, `Accepted`). Add more rows if a risk has several concerns.
- **At release:** turn any Value or Usability risk that is still unvalidated into one or two questions in the In-App Feedback Form (`6 Release Checklist`).
- **Done when:** all four risks have been checked, and each major risk is resolved or explicitly accepted with evidence.

### Step 4: Record Key Decisions and Principles

- **Tab:** `4 Decisions & Principles` in the same Feature Spreadsheet. **Owner:** Product Manager, with the Engineering Partner and Designer.
- **Do this:**
  - **4.1 Decision Log:** add a row for every settled decision: ID (`D-1`, `D-2`), date, decision, context or question, options considered, rationale, decided by, affected flow or story IDs, and status (`Open`, `Decided`, `Revisit`). If a decision is made in Slack, a meeting, or a spreadsheet comment, copy it here.
  - **4.2 Product Principles and Design Principles:** The product as a whole has a defined set of product principles and design principles, and no feature can violate them. Design principles are an extension of the product principles that zoom in on the experience. List the two types separately:
    - **Inherited, product-wide:** copy in the product-wide product principles and the product-wide design principles from the Product Knowledgebase, one per row, with Scope `Product-Wide (Parent, KB)`.
    - **Feature-specific, if required:** add any product principles or design principles specific to this feature, with Scope `Feature-Specific`. For example, the Center Button rule *"Gateway > Dedicated IP > Shared Network priority"*. Feature-specific principles can add rules but cannot contradict the product-wide principles.
    - Principles are owned by Functional leaders. In case of any missing principle or confusion, consult them.
  - **4.3 New Global Principles Discovered on This Feature:** While working on a feature, the team may discover a new product principle or design principle that applies at the global product level. In that case, update the parent principles (the product-wide set in the Product Knowledgebase), and make sure none of the existing features violate the new principle. Record the new principle, the Functional leader consulted, whether the parent principles were updated, and the review of existing features for violations.
  - **4.4 Principles Check Before Handover to Engineering:** after the detailed journeys are drawn in Step 5, and before handover, check the feature's key flows, its decisions, and its detailed journeys against the product-wide product principles and design principles. In 4.2, mark whether the feature complies with each inherited principle, and confirm that no feature-specific principle contradicts them.
- **Done when:** no settled decision lives only in comments or chat; the inherited and feature-specific product principles and design principles are written down; any newly discovered global principle is recorded, with the parent principles updated and existing features checked for violations; and the principles check before handover is complete.

### Step 5: Define the Detailed Journeys in Miro

- **Where:** Miro. Journeys are not drawn in the spreadsheet. Link each one from the `Design / Miro Link` column on `2 Key Flows` in the feature's Feature Spreadsheet. **Owner:** The Product Manager defines the detailed journeys, with the Product Designer. The Engineering Partner can add what happens behind the scenes, such as account creation in the CRM or provisioning of services, but the Product Manager owns the journey.
- **When:** After Steps 2 to 4 are done for the feature, and before the feature is handed over to engineering.
- **Why:** Defining these journeys is a critical step for product managers to think through the problem and explain the requirements to the system.
- **Do this:**
  1. Draw a detailed journey in Miro for each key flow of the feature, or for a group of flows that share one journey. A journey is a flowchart of how the interaction unfolds between the user and the app.
  2. Give the journey a **title**, and start it with a **Start** circle and end each path with an **End** circle.
  3. Show the **screens, user actions, and system actions** as rectangles. Include what the system does, not only what the user sees, such as backend requests, session changes, account creation, or analytics events.
  4. Show **decision questions** as diamonds, with arrows labelled Yes or No, or labelled with the action that leads down that path (for example, *[User clicks on Purchase]*).
  5. Draw the **failure and error paths**, such as a failed request, not only the happy path.
  6. Link to **other journeys** with a circle that names the other flow, such as *Route to Login* or *Purchase Flow*.
  7. Add **notes** for later phases or deprecated paths, such as sticky notes marked *phase 2* or *deprecated flow*.
  8. Use Miro comments for questions and discussion. If a comment settles a decision, copy that decision into `4 Decisions & Principles`.
  9. On `2 Key Flows`, put the link to each flow's detailed journey in the `Design / Miro Link` column. If the row already has a design link, keep it and add the journey link next to it.
  10. Before handover to engineering, check the key flows, the decisions, and the detailed journeys against the product-wide product principles and design principles. Record the result in `4.4 Principles Check Before Handover to Engineering` on `4 Decisions & Principles`. If this work reveals a new product principle or design principle that applies at the global product level, record it in 4.3.
- **Example:** the Miro board *Signup, Login & Purchase Journeys* shows many of these journeys on one canvas: https://miro.com/app/board/o9J_kl2H-b0=/?share_link_id=872479719287
- **Done when:** every key flow has a detailed journey in Miro that shows the user's path and the system's behaviour, including branches, failure paths, and links to other journeys; every journey is linked from `Design / Miro Link` on `2 Key Flows`; any decision settled in Miro comments is in the Decision Log; and the key flows, decisions, and detailed journeys have been checked against the product-wide product principles and design principles, with the result recorded in 4.4. The feature is then ready to hand over to engineering.

### Optional Extra Tab: Events and Logic Tables

- **Tab:** `Optional Events & Matrix` in the Feature Spreadsheet. It is not a step. Add it only when a feature needs it.
- **Add it when** the feature needs analytics or audit events defined before development starts, or when several states or user roles interact.
- **Fill in:**
  - **Events:** module, `snake_case` event name (for example, `console.invite_users`), trigger, B2B audit log copy, key properties, and whether the Mixpanel Lexicon is updated.
  - **State or roles matrix:** one row per action or case, one column per condition or role (`Admin`, `Sub-Admin`, `Member`, `Billing`), the expected behaviour, and any conflict rule.

### Step 6: Complete the Release Checklist

- **Tab:** `6 Release Checklist` (one per release). Start after the feature work, including the detailed journeys in Step 5, is done. The Product Manager coordinates it with QA, Engineering, Design, Support, Product Marketing, and Information Security.
- **Do this:** work through the checklist in its three phases: **Pre-Release** gates (testing, the Product + Design Leader demo, a check that the release's features do not violate the product-wide product principles and design principles, Information Security signoff, Support readiness, Knowledgebase updates), **Post-Release** launch tasks, and **Monitoring** during rollout. Mark rows that do not apply to your product as `NA`.
- **Done when:** all applicable Pre-Release gates are `Done` before rollout starts, and Post-Release and Monitoring items are completed as the rollout proceeds.

### Step 7: Track Phased Rollout and Health

- **Tab:** `7 Rollout & Health` (one per release).
- **Do this:** ramp the release step by step (`Baseline`, `1%`, `5%`, `20%`, `50%`, `75%`, `100%`), and record happiness, adoption, task success, and platform health at each step before increasing the percentage. Halt the rollout if a critical regression appears. Use **7.2 Co-existence & Legacy Migration Q&A** only when old and new versions or tiers co-exist.
- **Done when:** the release is at 100% rollout with healthy metrics, and any follow-up fixes are logged.

---

## 3. Worked Example (Illustrative)

*Example only. It uses existing PureVPN patterns (the `Kobe` persona and `Connect via Country`) to show one feature moving through Steps 1 to 5.*

**Step 1: `1 Stories Doc`**

| ID | Value Offering | Target Persona | User Story | MoSCoW | Platforms | Acceptance Criteria |
| --- | --- | --- | --- | --- | --- | --- |
| `S-001` | VPN | Kobe | As Kobe, I want to connect by picking a country so that I can browse privately or unblock content with minimal effort. | `M` | Win, Mac, iOS, And | When Kobe picks a country, the app connects without extra setup. |

*VPN is picked as a key feature, so it gets its own Feature Spreadsheet.*

**Step 2: `2 Key Flows` in the VPN Feature Spreadsheet**

| # | CRUD / Flow Group | Target Persona | Flow | Exists Elsewhere? | Needs Reconsideration? | Design / Miro Link |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Core | Kobe | Connect via Country | Y | N | `<Miro / Figma URL>` |
| 2 | Edge Case | Kobe | Switch country while already connected | Y | Y | `<Miro / Figma URL>` |

**Step 3: `3 Four Risks` in the same Feature Spreadsheet**

| Risk Type | Risk | Mitigation Plan | Owner | Status |
| --- | --- | --- | --- | --- |
| Usability (UX) | Can Kobe switch country without an accidental disconnect, and is connecting still simple? | Test the prototype with Kobe; add 1–2 questions to the In-App Feedback Form for any open concern. | Designer / Product Manager | Open |
| Value | Does Kobe need country picking on the home screen, or is one-tap connect enough? | Check Mixpanel usage data and support feedback. | Product Manager | In Progress |
| Business Viability | Does auto-connecting meet our privacy promises and cost to serve? | Review with Information Security and Product Leadership. | Product Manager | Resolved |
| Technical Feasibility | Can we keep `UTC` (Unable to Connect) and `TTC` (Time to Connect) healthy across platforms? | Review connection logic and dependencies with the Engineering Partner. | Engineering Partner | In Progress |

**Step 4: `4 Decisions & Principles` in the same Feature Spreadsheet**

- **Decision Log (`D-1`):** *Never disconnect an active VPN session without user consent when switching countries.* Context: should tapping a new country disconnect immediately? Rationale: matches the product-wide principle of no disconnect without consent. Decided by: Product Manager and Designer. Affects: Flow 2, `S-001`. Status: `Decided`.
- **Principles (4.2):** list the inherited product-wide product principles (for example, *no disconnect without consent*) and the inherited product-wide design principles (for example, *use native platform components*) separately, then add any feature-specific principles if required.
- **Principles check before handover (4.4):** after the Step 5 journeys are drawn, check that both flows, decision `D-1`, and both detailed journeys follow the product-wide principles, and record the result.

**Step 5: Detailed journeys in Miro, linked from `2 Key Flows`**

After the decisions are recorded, draw a detailed journey in Miro for each key flow, before handing the feature to engineering. For example, the journey for *Connect via Country* starts at Start, shows Kobe picking a country, the app's connection request, the connected screen, and the path when the connection fails, and ends at End. Paste the Miro link to that journey in `Design / Miro Link` on the flow's row.

| # | Flow | Design / Miro Link |
| --- | --- | --- |
| 1 | Connect via Country | `<Miro link to the Connect via Country journey>` |
| 2 | Switch country while already connected | `<Miro link to the Switch country journey>` |

---

## Appendix: Reference

### A. Knowledgebase and Personas

- **Product Knowledgebase:** check the `Features`, `Apps vs Features - Detailed`, `Feature Flows`, `Feature Docs`, and `Design Principles` tabs to see whether the feature exists on other platforms and which product-wide principles apply. The product as a whole has a defined set of product principles and design principles, and no feature can violate them. Product principles include *the user should not be disconnected without consent* and *if a user explicitly requests a particular configuration, we cannot change it without their consent*. Design principles are an extension of the product principles that zoom in on the experience, for example *follow the platform guidelines and use native components* and *keep the information hierarchy consistent across platforms*. These parent principles are updated whenever a feature reveals a new global principle. They are owned by Functional leaders; in case of any missing principle or confusion, consult them. The Knowledgebase is updated before and after release as part of `6 Release Checklist`.
- **Personas:** check `Persona Summary` and `Value Proposition vs Personas` so each story and flow is tagged with the right user.
  - **PureVPN:** `Kobe`, the everyday user on laptop and phone who streams, unblocks content, and wants privacy and security; and `Kobe+`, who also uses advanced features such as split tunneling, multiport, and dedicated IP.
  - **PureDome:** B2B roles (`Admin`, `Sub-Admin`, `Member`, `Billing`, `Compliance Officer`, `Security Analyst`) or customer profiles such as `Marketing Agency without IT`.

### B. Roles and Cadence

| Role | Part in This Workflow |
| --- | --- |
| **Product Manager** | Owns the Stories Doc, the Feature Spreadsheets, the Value and Viability checks, the detailed journeys in Miro, the principles check before handover, release review, and rollout monitoring |
| **Engineering Partner (EP)** | Checks Technical Feasibility, defines events and logic tables, can add behind-the-scenes system behaviour to the detailed journeys that the Product Manager defines, and supports Information Security signoff |
| **Product Designer** | Co-owns Key Flows, Usability checks, and the detailed journeys, and updates Feature Flows in the Knowledgebase |
| **Functional Leaders** | Own the product-wide product principles and design principles. Consult them if a principle is missing or unclear, and when a newly discovered global principle needs to be added to the parent principles |
| **Project Manager** | Owns the release schedule, capacity, and Monday sprint checks |

The team plans by quarter and ships in fixed release weeks, with a Monday progress check and Product + Design Leader reviews before release. The quarterly planning and development processes are described in "The Broader Process". In the development process, the Head of Product + Head of Design vet the solution, flow, and scope of work at Gate 3 and decide on release at Gate 4; PMO attaches the supplementary Miro/ Figma material to Jira tasks; and the EP shares the proposed solution with the Bizsec team before engineering begins execution.

### C. Glossary

**CRUD:** Create, Read, Update, Delete, used to group admin and B2B flows. **HEART:** Happiness, Engagement, Adoption, Retention, Task Success. **MoSCoW:** Must (`M`), Should (`S`), Could (`C`), Won't (`W`). **Parent principles:** the product-wide set of product principles and design principles in the Product Knowledgebase, which no feature can violate. **Detailed journey:** a Miro flowchart of how the interaction unfolds between the user and the app for a key flow, including system behaviour, drawn before engineering handover (Step 5). **SVPG:** Silicon Valley Product Group, source of the four product risks. **UTC / TTC / UTB:** Unable to Connect, Time to Connect, Unable to Browse (platform health metrics).

### D. Open Questions

1. **`Phase` column on `2 Key Flows`:** kept as a sequence tag (for example, Phase 1 vs. Phase 2), not a priority. Keep it or remove it?
2. **`6 Release Checklist`:** one tab for both PureVPN and PureDome (non-applicable rows marked `NA`). Keep one tab, or split it by product?
3. **Grey-shaded rows** in older flow sheets: retire them in favour of the `Status` and `MoSCoW` columns?

**Sources:** Built from the PureVPN and PureDome Knowledgebase, Personas, quarter planning playbook, the diagrams *Quarterly Planning - Draft 4* and *Development Process - Draft 2* (shared 20 December 2026), backlog and feature-flow sheets, PureDome feature specs, Opportunity Briefs, Release Checklists, Phased Rollout Template, and the Miro board *Signup, Login & Purchase Journeys* with its detailed journeys.
