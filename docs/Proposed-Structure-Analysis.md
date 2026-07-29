# Analysis: Proposed SharePoint Structure vs. Project Plan

**Date:** 2026-07-29  
**Status:** Historical — recommendations **absorbed into [project plan v5.0](ER-SharePoint-Migration-Project-Plan.md)**  
**Sources:** SME draft “Overview of Main Structure” vs. earlier plan versions  

> Prefer the v5.0 plan for decisions. This memo remains for background on how the SME draft was interpreted.

---

## Executive verdict

The draft is a useful **inventory of real ER work**. It should **not** be implemented as a deep folder tree with case workspaces in SharePoint.

| Dimension | Proposed structure | Plan v4.0 | Verdict |
|---|---|---|---|
| North star | Comprehensive operational file cabinet | Find in &lt;30 seconds; migrate less | Plan wins for sustainability |
| Case content | **2.1 ER Case Work by Case #** | HRA = finals; Case WIP = active drafts (replaces personal folders) | **Reconcile via WIP lifecycle — not a hard ban** |
| Restricted HR files | Full **§3 Personnel Records** (employee files, leave, corrective action) | Restricted libraries only if true need; PII/case-adjacent risk | **High risk — likely out of scope or separate secure store** |
| Tools & templates | Strong forms / templates / guides taxonomy | Aligns with Forms & Templates + Guides libraries | **Adopt (flattened)** |
| Home / Start Here | Quick links + “My Active Cases” + FAQ | Home = 8–12 task pins, not a case dashboard | Keep quick links; **drop My Active Cases** (belongs in HRA) |
| Metadata | Owner, Case/Issue Type, Status, Dept, View Restrictions + heavy case fields | Tiny required set: Type, Category, Status, Owner, Review Date | Merge carefully; **do not require case fields site-wide** |
| Depth | ~8 top areas, many nested folders | Shallow libraries + views | Flatten; use metadata/views instead of 3–4 folder levels |
| Archive | “Same as 1–7?” + HRA attachments not in HRA | Status=Archived or Archive library; no dual masters | Prefer **Status/views**, not a parallel tree |
| Maintainability | One person cannot govern this tree + case metadata | One builder + quarterly checklist | Proposal **overbuilds** for stated capacity |

**Bottom line:** Keep the draft as a **content map** for triage. Implement a **slimmed SharePoint hub** (tools, policies, reference, ops) **plus a restricted Case WIP library** that replaces analyst personal shared-drive folders for active drafts. **Finals stay in HRA.** Do not build a permanent case archive or personnel file system in the open hub.

---

## Important clarification: WIP vs final (current team practice)

The team already separates stages of work:

| Stage | Today | Target |
|---|---|---|
| Work in progress | Analyst **individual folder** on the shared drive | SharePoint **Case WIP** (by Case #, team-visible to covers) |
| Final documents | **HR Acuity** | **HR Acuity** (unchanged) |

That means §2.1 “ER Case Work” in the SME draft is not asking SharePoint to replace HRA—it is asking for a better home for **drafts**. The plan’s earlier “never put case files in SharePoint” line was too blunt. The refined rule:

> **HRA = finals / case record. SharePoint Case WIP = active drafts only. Personal analyst folders = retire.**

Risks of keeping WIP in personal folders: coverage gaps when someone is out, inconsistent structure, no intake rules, and migration of years of personal clutter.

---

## What aligns (adopt)

### 1. Start Here → Home page (partial)

- **Quick links** to HRA, Legacy ERDB, PeopleSoft, W/C Claims, etc. fit the plan’s Home as a findability surface.
- Cap at **8–12** total pins (system links + top docs combined, or a small “Systems” group plus doc pins).
- **FAQ** can be one pinned page/doc if SMEs maintain it.

### 2. Tools & Templates → core Day-1 / Wave 1 libraries

Proposed **§4** maps cleanly to the plan:

| Proposal | Plan library / approach |
|---|---|
| 4.1 Forms | Forms & Templates (Document Type = Form) |
| 4.3 Templates | Forms & Templates (Document Type = Template; Category = ER/INV, Arbitration, Attachments, etc.) |
| 4.4 Letterheads | Forms & Templates or Team Ops |
| 4.5 Guides / SOPs | Investigation Guides (+ Team Ops for non-INV SOPs) |
| 4.2 ER Training & Development (team learning) | Team Ops or a thin “Training” category—not a deep folder tree |

**Recommendation:** Implement as **1–2 libraries** with metadata (`Document Type`, `Category`), not five nested folder branches.

### 3. Policies and Procedures

- Matches plan **Policies** library.
- Tag by topic / status as proposed; keep vocabulary controlled and small.

### 4. Org charts + department directories / POCs

- Fits **Organizational / Team Ops** reference content.
- Prefer a short maintained list or page over deep “assignments by department” folders that go stale.

### 5. Reference materials (non-case)

- Law updates, published articles, HRA annual study → **Reference** library or Status=Archived/Current with Category.
- Plan already allows archive-by-status; proposal’s definition (“will not be revised; archive when no longer applicable”) is sound.

### 6. Metadata ideas worth keeping (narrowed)

| Proposed tag | Recommendation |
|---|---|
| Owner (multi) | Keep; plan already requires Owner |
| Status (Active/Archived) | Keep; align values with plan: Draft / Current / Archived |
| Portfolio/Department/Division | Optional later; not required for MVP |
| Case/Issue Type | Only on **templates/guides** as Category values—not as case-file metadata |
| View Restrictions | Prefer **separate libraries + permissions**, not a metadata field pretending to be security |

---

## Hard conflicts (must resolve)

### A. §2.1 ER Case Work (by Case #) — refine, don’t reject

**Updated read:** This area maps to **WIP**, not to replacing HRA finals.

| Do | Don’t |
|---|---|
| Restricted **Case WIP** library | Open hub folder tree mixed with templates |
| Organize by **Case #** (not analyst name) | Recreate “Monica’s folder / Jose’s folder” |
| Minimal WIP tags: Case #, Owner, Active/Ready for HRA/Closed | Full party-name dossier metadata unless legally required |
| **Exit rule:** after final is in HRA, clear WIP on a short clock | Keep closed case packs forever in SharePoint |
| Migrate **active** WIP only | Lift-and-shift every historical personal folder |
| Home link: Open HRA + “Active WIP” view | “My Active Cases” as a SharePoint case system |

**HRA attachments not uploaded to HRA (proposal §8):** Still dangerous as a bulk Archive dump. Treat as a one-time cleanup project: upload true finals to HRA; put only *active* drafts into Case WIP; dispose of orphan clutter.

### B. §3 ER Personnel Records & Administration (restricted)

Employee files, leave/accommodation, performance/corrective action, hiring records are **personnel/PII systems**, not a document findability hub.

**Recommendations:**

- Treat as **out of scope** for the ER SharePoint migration MVP unless there is a mandated records system gap.
- If required, use a **separate restricted site** (Manager/PHRA only), not a folder under the team hub with a “View Restrictions” tag.
- Metadata cannot replace permissions; “Confidential” as a column does not secure files.

### C. “My Active Cases” on Start Here

Conflicts with findability Home and with Acuity-as-SoR.

**Recommendation:** Replace with **Open HRA** (and optionally Legacy ERDB) quick links. Personalized case queues belong in the case system.

---

## Structural risks (overbuilding)

### Too many top-level areas

Proposal spans roughly: Start Here, Work Folders (6+ subtypes), Personnel, Tools, Org Info, Dept Directories, Policies, Reference, Metrics/Reports, Archive.

Plan v4.0 targeted ~4–5 libraries. Expanding to 8–10 top areas plus case/personnel trees will:

- Recreate shared-drive browsing
- Blow the quarterly 60–90 minute governance budget
- Dilute the 30-second principle

**Recommended target IA (reconciled):**

| Library / area | Includes from proposal | Excludes |
|---|---|---|
| **Home (page)** | Quick links, FAQ, top templates/guides | My Active Cases as content |
| **Forms & Templates** | §4.1–4.4 | Filled case forms |
| **Guides & SOPs** | §4.5, training SOPs | Case examples with real PII |
| **Policies** | §5 / policies & procedures | — |
| **Team Ops & Reference** | Org charts, POC directories, law updates, articles, schedules that are team resources | Case work, personnel files |
| **Training (optional fold-in)** | §2.3 materials that are reusable team assets | Session rosters with employee PII if retention/sensitivity is high—confirm with SMEs |
| **Metrics & Reports** (Wave 2+) | §7 if actively used and owned | Or link out if owned elsewhere |
| **Restricted Personnel** | Only if approved as separate site | Not under main hub |
| **Case WIP** (restricted) | Active drafts by Case #; replaces personal shared-drive folders | Long-term finals (those stay in HRA); historical personal dumps |

### Folder depth vs. metadata

Examples like Guides → ER/INV → SOPs → by case type should become:

- One Guides library  
- `Document Type` = Guide or SOP  
- `Category` = PR/RTFC, DMV, I-9, Attendance, Arbitration, etc.  
- Views: By Category, Current only  

Same pattern for Forms and Templates.

### Archive as parallel tree

Proposal asks whether Archive mirrors 1–7. **No.** Use **Status = Archived** (and Archive views). A second full tree doubles maintenance and breaks findability.

### Training attendance / rosters

§2.3.C attendance records may contain employee data and one-time materials. Decide: retention need vs. clutter. If kept, restricted location + clear owner; do not mix with blank training decks on Home.

### Work folders that are really ticket queues

Attorney requests, CPRA/subpoenas, case assignment/rotations may be **process trackers**, not document libraries. Prefer:

- Existing ticketing/case tools if available, or  
- A simple SharePoint **list** (not a document dump per request), or  
- Templates + a short SOP in Guides—without a growing request folder tree

---

## Metadata reconciliation (concrete)

**MVP required (keep plan set):**

1. Document Type  
2. Category (controlled list—absorb useful case-type labels for *templates/guides only*)  
3. Status: Draft / Current / Archived  
4. Owner  
5. Review Date (for Current)

**Do not implement site-wide:**

- Case Number, Investigator, Involved Party Name(s), Secondary parties, Case Status Active/Closed on the document hub  
- View Restrictions as a substitute for unique permissions  

**Wave 2 optional:**

- Department / Portfolio (if it improves filters without becoming mandatory noise)  
- Multi-select Category only if SMEs commit to maintaining the list  

**Category starter list (from proposal, for templates/guides/policies—not cases):**  
At-Will Release, EEOC/DIR, PR/RTFC/C35, Arbitration/Settlement, CPRA/Subpoena, Attorney Request, Training, Policy, Org/Reference, Metrics—trim with SMEs to ≤15 values for MVP.

---

## Phasing impact

| Phase | Do | Do not |
|---|---|---|
| **MVP** | Home quick links; Forms & Templates; Guides/SOPs; Policies; tiny metadata; Day-1 50–100 docs | Case libraries; personnel site; full metrics tree; email archive |
| **Wave 2** | Reference materials; org/POC directories; reusable training materials; metrics if owned | HRA attachment backlog dump |
| **Only with formal exception** | Restricted personnel site; any non-HRA case working area | Mixing those into the open hub |

Update plan §5.1 and §11.3 after Director/SME decision on conflicts A and B.

---

## Decision checklist for SMEs / Director

- [ ] Confirm: **Finals stay in HRA**; SharePoint Case WIP is for **active drafts only** (replaces analyst personal folders)
- [ ] Approve Case WIP exit/retention rule (e.g., clear within 30–90 days after HRA filing)
- [ ] Confirm: **Personnel records** stay out of MVP (or approve a separate restricted site)
- [ ] Approve **flattened libraries** (hub + Case WIP) vs. implementing the draft folder outline as-is
- [ ] Approve **MVP metadata** for hub (5 fields) and minimal WIP fields (Case #, Owner, Status)
- [ ] Decide fate of **historical personal folders / HRA attachment backlog** (active WIP only vs. one-time cleanup)
- [ ] Decide whether **Attorney / CPRA / Assignments** are lists, SOPs+templates, or another system
- [ ] Rewrite Home: systems quick links + top docs + Active WIP view link; HRA for official case record

---

## Suggested one-line guidance to take back to authors of the draft

> Finals stay in HRA. SharePoint gives the team a shared Case WIP area by case number—so drafts are not trapped in personal shared-drive folders—plus a simple hub for templates, policies, and guides. When the final is filed in HRA, WIP is cleared so SharePoint never becomes a second case archive.
