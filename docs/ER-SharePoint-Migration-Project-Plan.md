# Employee Relations Team SharePoint Migration Project Plan

**Version:** 5.0 (Reconciled)  
**Attributes:** Self-Managed | Low Budget | Findability-First  
**Status:** Ready for SME / Director confirmation  
**Supersedes:** v3.0–v4.1 and the separate structure-analysis recommendations (now absorbed here)

This version reconciles: (1) the findability-first migration plan, (2) the SME “Overview of Main Structure” draft, and (3) current practice—**finals in HR Acuity; WIP in analyst personal shared-drive folders**.

---

## Context

Documents on the shared drive are hard to find. Prior organization attempts failed without governance. Director buy-in is in place. One person builds the site with three ER SMEs.

**Systems of record**

| Work type | System |
|---|---|
| Case record and **final** documents | **HR Acuity (HRA)** |
| **Active WIP** drafts (letters, reports in progress) | **SharePoint Case WIP** (replaces personal shared-drive folders) |
| Reusable team resources (policies, forms, templates, guides) | **SharePoint document hub** |

The SME structure draft is treated as a **content map**, not a folder blueprint. SharePoint uses **shallow libraries + metadata + views**, not a deep clone of the shared drive.

---

## Principle

> **The team finds what they need in under 30 seconds, without asking anyone.**

**Operating bias:** Migrate less. Tag better. Retire personal WIP folders. Sunset migrated shared-drive paths. Keep the model small enough for one person to maintain quarterly.

---

## 1. Problem this migration solves

The team loses time hunting policies, forms, templates, and guides in a disorganized shared drive. Personal analyst folders hide active WIP from covers and handoffs.

SharePoint succeeds when:

- Home links open high-frequency systems and documents in seconds  
- Search and metadata find content without deep folder browsing  
- Active case drafts are shared by **Case #**, not trapped under a person’s name  
- Finals remain authoritative in HRA (no second case archive)  
- One person can run a 60–90 minute quarterly governance pass  

---

## 2. What lives where

### 2.1 Lifecycle (authoritative)

```text
WIP draft (Case WIP by Case #)
        → review
        → Final filed in HR Acuity
        → Case WIP cleared (short retention, then delete)
```

| Stage | Today | Target |
|---|---|---|
| Work in progress | Analyst **individual** shared-drive folder | SharePoint **Case WIP** by Case # |
| Final / filed | **HR Acuity** | **HR Acuity** (unchanged) |
| Team resources | Scattered on shared drive | SharePoint hub libraries |

### 2.2 Decision table

| Content | System | Notes |
|---|---|---|
| Case record, notes, **final** docs | HRA | System of record |
| Active case **WIP** drafts | Case WIP library | By Case #; team-visible for coverage |
| Blank forms, templates, letterheads | Forms & Templates | No case PII |
| Guides / SOPs / case-type how-tos | Guides & SOPs | Reusable only; no real case examples with PII |
| Policies & procedures | Policies | Tag by topic/status |
| Org charts, POC directories, law updates, articles | Team Ops & Reference | Prefer pages/lists over deep folders |
| Reusable training decks / materials | Team Ops & Reference (Category = Training) | Rosters: confirm sensitivity before storing |
| Metrics & reports | Wave 2+ if owned | Or link out if owned elsewhere |
| Attorney / CPRA / assignment **tracking** | List or existing tool + SOP/templates | Not a growing document dump per request |
| Employee personnel files (hire, leave, corrective action, etc.) | **Out of scope** for this hub | Separate restricted site only if leadership mandates |
| Historical personal-folder clutter | Do not migrate wholesale | Active WIP only; one-time cleanup for true finals → HRA |
| “HRA attachments not in HRA” backlog | One-time cleanup | Upload finals to HRA; do not Archive-dump into SharePoint |

### 2.3 Case WIP rules

1. **Purpose:** Staging only—until the final is in HRA  
2. **Structure:** One folder/document set **per Case #**—never per analyst name  
3. **Permissions:** ER investigators/managers; external sharing **off**  
4. **WIP metadata:** Case Number; Owner/Investigator; WIP Status (`Active` / `Ready for HRA` / `Closed – clear`)  
5. **Keys:** Prefer Case #; avoid party-name dossier metadata unless legally required  
6. **Exit rule:** After HRA filing, clear WIP within **30–90 days** (Director confirms number)  
7. **Home:** Link to HRA + “Active WIP” view—not a party-file case dashboard  
8. **Migration:** Active cases only—no lift-and-shift of every historical personal folder  

### 2.4 Never treat SharePoint as

- Long-term home for **final** case documents  
- A dump of every historical analyst folder  
- A personnel records system inside the open hub  
- A place for guest/anonymous sharing of case WIP  

---

## 3. Success metrics and Definition of Done

### 3.1 Metrics

| Metric | Target | How measured |
|---|---|---|
| Time-to-document (hub) | Median &lt; 30 seconds on 10 common tasks | Timed walkthrough at go-live and after first quarterly review |
| Ask rate | Decline vs. baseline | “Where is X?” pings / month |
| Hub metadata completeness | ≥ 95% of Current items | Required columns |
| Case WIP adoption | Active cases use Case # WIP—not personal folders | Spot check + SME attestation |
| WIP exit hygiene | Closed WIP past retention cleared | Quarterly WIP exit check |
| Governance adherence | Quarterly checklist on schedule | Dated checklist on file |

### 3.2 Definition of Done — MVP go-live

1. Hub libraries live with permissions and required metadata  
2. **Case WIP** live with Case # structure, WIP metadata, and published exit rule  
3. Home live: system quick links + top docs (**8–12** pins total) + links to HRA and Active WIP  
4. Day-1 hub corpus (**50–100** Current docs) migrated, tagged, searchable  
5. Active WIP migrated for **in-flight cases only** (SME-agreed list)  
6. Governance one-pager published (RACI, intake, quarterly checklist, WIP exit)  
7. Migrated shared-drive hub paths + retired personal WIP folders for cutover cases set **read-only**  
8. SME sign-off on Day-1 corpus, Home pins, and WIP rules  

---

## 4. Content inventory and triage

Do **not** lift-and-shift the shared drive.

| Bucket | Action |
|---|---|
| **Hub – Keep (Current)** | Migrate to Policies / Forms & Templates / Guides / Team Ops with hub metadata |
| **Hub – Archive** | Status = Archived (same libraries); not on Home |
| **Case WIP – Active** | Move in-flight drafts into Case # folders |
| **Finals stranded on drive** | Upload to HRA (cleanup project)—not SharePoint Archive |
| **Do not migrate** | Duplicates, personal clutter, obsolete drafts, closed packs already in HRA |

**Inventory steps**

1. Time-boxed shared-drive walk with SMEs  
2. Pick Home pins (systems + docs ≤ 12)  
3. Build Day-1 hub Keep list (50–100)  
4. Build **active Case #** WIP list (current caseload only)  
5. Flag stranded finals for HRA upload queue  
6. SME sign-off before upload  

**Bias:** No clear owner and no clear audience → does not migrate.

---

## 5. Information architecture (reconciled)

SME draft sections map to **libraries and metadata**, not deep folder trees.

### 5.1 Target libraries

| Library | From SME draft (approx.) | Purpose |
|---|---|---|
| **Home (page)** | §1 Start Here | Quick links, FAQ, top docs; link HRA + Active WIP |
| **Forms & Templates** | §4.1–4.4 | Forms, templates, letterheads, attachment packs |
| **Guides & SOPs** | §4.5 (+ reusable training SOPs) | How-tos by Category (views, not nested trees) |
| **Policies** | Policies & procedures | Current/archived via Status |
| **Team Ops & Reference** | Org info, directories/POCs, reference materials, reusable training | Shallow; Category filters |
| **Case WIP** (restricted) | §2.1 ER Case Work | Active drafts by Case # only |
| **Metrics & Reports** | §7 | **Wave 2+** if owned; else link out |

**Out of this hub:** SME §3 Personnel Records (separate site only if mandated).

**Not document libraries by default:** Attorney requests, CPRA/subpoenas, case assignment/rotations → **list or other tool** + templates/SOPs in the hub.

### 5.2 Flattening rule

Example — do **not** build: Guides → ER/INV → SOPs → by case type folders.

Do build: one **Guides & SOPs** library + `Document Type` + `Category` + views (**By Category**, **Current only**).

### 5.3 Archive rule

Do **not** mirror a second full tree. Use **Status = Archived** and Archive views. Closed case packs do not live in Archive—they live in HRA or are disposed.

### 5.4 Hub metadata (required)

| Field | Values / notes |
|---|---|
| **Document Type** | Policy, Form, Template, Guide, Process, Other |
| **Category** | Controlled list (≤ ~15 for MVP); SME-owned |
| **Status** | Draft, Current, Archived |
| **Owner** | Person or role |
| **Review Date** | Required when Status = Current |

**Category starter list (trim with SMEs):**  
At-Will Release; EEOC/DIR; PR/RTFC/C35; Arbitration/Settlement; CPRA/Subpoena; Attorney Request; Training; Policy; Org/Reference; Metrics; Disciplinary Process; Attendance; DMV; I-9; General.

**Not on the hub site-wide:** Case Number, party names, investigator-as-case-field, “View Restrictions” as fake security.

### 5.5 Case WIP metadata (separate library)

| Field | Values |
|---|---|
| Case Number | Text/choice as used in HRA |
| Owner / Investigator | Person |
| WIP Status | Active / Ready for HRA / Closed – clear |

### 5.6 Standard views

**Hub:** Current only; By Category; Forms A–Z; Needs review; Archived  
**Case WIP:** Active; By Investigator; Ready for HRA; Closed – clear (for exit pass)

### 5.7 Search

Validate Day-1 and Home-linked docs; promoted results for top pins where available.

---

## 6. Home page

Home is a **findability surface**, not a newsletter or case dashboard.

| Include | Exclude |
|---|---|
| System quick links (HRA, Legacy ERDB, PeopleSoft, W/C Claims, etc.) | “My Active Cases” as SharePoint content |
| Link to **Active WIP** view | Stats, promos, dense secondary content |
| Top Current templates/guides/policies | Deep folder navigation |
| Optional FAQ pin | Party-name case listings |

**Cap: 8–12 pins total** (systems + docs). Review quarterly; new pins displace old ones at the cap.

---

## 7. Permissions and sharing

| Rule | Default |
|---|---|
| Hub membership | ER team (+ approved HR partners) |
| Case WIP | Investigators/managers as agreed; tighter if required |
| External sharing | **Off** |
| Guest / anonymous links | **Not allowed** |
| Personnel content | Not in this hub |
| Security model | Real library/site permissions—not a “View Restrictions” column |

Permission changes go through Builder or Backup Owner.

---

## 8. Delivery phases

### Phase 0 — Foundations

- Confirm this reconciled decision table (HRA finals / Case WIP / hub)  
- Confirm WIP retention window (30–90 days)  
- Confirm personnel out of scope (or separate project)  
- Finalize libraries, Category list, hub + WIP columns  
- Stand up site, views, permissions  
- Publish governance one-pager  

### Phase 1 — MVP

- Migrate Day-1 hub corpus (50–100)  
- Stand up Case WIP; migrate **active** case drafts only  
- Build Home (quick links + pins + HRA + Active WIP)  
- Validate search + timed retrieval  
- Read-only cutover for migrated hub paths and cutover personal WIP folders  
- SME sign-off → **MVP go-live**  

### Phase 2 — Waves

- Reference materials, directories/POCs, reusable training  
- Metrics & reports if owned  
- Attorney/CPRA/assignment **lists** (if needed) + related templates  
- One-time **stranded finals → HRA** cleanup (not SharePoint Archive)  
- Each wave: triage → migrate → tag → sign-off → shared-drive read-only  

### Phase 3 — Stabilize

- Finish shared-drive sunset for migrated areas  
- First quarterly review (hub Needs review + WIP exit)  
- Adjust Home pins and Category list from real usage  
- Freeze nice-to-haves that do not serve the 30-second principle  

---

## 9. Shared-drive sunset

1. Announce cutover dates per wave  
2. Migrated hub paths → **read-only** after sign-off  
3. Personal WIP folders for cutover analysts/cases → **read-only**, then retire  
4. 30–60 day overlap with SharePoint Home as default entry  
5. Pointer file: “Team resources and Case WIP live on ER SharePoint; finals in HRA”  
6. No dual editable masters for Current hub docs or active WIP  

---

## 10. Governance

### 10.1 RACI

| Activity | Builder | Backup Owner | SME content owners | Director |
|---|---|---|---|---|
| Site structure, views, permissions | A/R | R (coverage) | C | I |
| Category vocabulary | R | C | A/R | I |
| Hub doc accuracy & Review Date | C | C | A/R | I |
| Case WIP hygiene / exit rule | R | R (coverage) | A/C (own cases) | A (retention policy) |
| Home pin list | R | C | A/C | I |
| Exceptions / priority conflicts | C | C | C | A |
| Quarterly checklist | A/R | R (coverage) | C | I |

**Backup Owner:** Name at kickoff.

### 10.2 Hub intake rule

No hub item in Current views or on Home without: Owner, Document Type, Status, Category, Review Date (if Current).

### 10.3 Case WIP intake rule

No new WIP folder without Case Number + Owner + WIP Status = Active.

### 10.4 Quarterly checklist (60–90 minutes)

1. Hub **Needs review** view—update, archive, or reassign  
2. Spot-check hub metadata (≥ 95% Current)  
3. Fix Home pins (stay within 8–12)  
4. Boundary check: finals in HRA; Case WIP = active drafts only  
5. **WIP exit pass:** clear Closed items past retention  
6. Confirm migrated shared-drive paths remain read-only  
7. Note ask-rate themes; fix findability gaps  
8. Date and file checklist  

*(Operational copy: [Quarterly-Governance-Checklist.md](Quarterly-Governance-Checklist.md))*

---

## 11. Risks, assumptions, out of scope

### 11.1 Risks

| Risk | Mitigation |
|---|---|
| Personal folders persist beside Case WIP | Read-only cutover + WIP adoption metric |
| WIP becomes permanent case archive | Exit rule + quarterly clear pass |
| SME draft rebuilt as deep folders | This reconciled IA; views over nests |
| Personnel PII in open hub | Out of scope; separate site if mandated |
| Stranded HRA attachments dumped into Archive | One-time HRA upload queue |
| Single-builder bottleneck | Backup Owner; documented checklist |
| Metadata decay | Intake rules; Needs review view |

### 11.2 Assumptions

- Director sponsorship continues  
- HRA remains SoR for finals  
- Team will use Case WIP for new active drafts after MVP  
- Standard SharePoint team site features available  

### 11.3 Out of scope

- Rebuilding HRA workflows  
- Full historical shared-drive / personal-folder migration  
- Personnel records hub (SME §3) inside this site  
- Custom SPFx / paid migration tools (unless later approved)  
- Org-wide intranet redesign  

---

## 12. Roles and kickoff checklist

### 12.1 Roles

| Role | Name |
|---|---|
| Builder | |
| Backup Owner | |
| SME 1 | |
| SME 2 | |
| SME 3 | |
| Director sponsor | |

### 12.2 Kickoff checklist

- [ ] Approve reconciled model: **HRA = finals; Case WIP = active drafts; hub = team resources**  
- [ ] Approve WIP retention window (30 / 60 / 90 days)  
- [ ] Confirm personnel records **out of scope** for this hub  
- [ ] Approve library list and flattened IA (no deep SME folder clone)  
- [ ] Approve hub metadata + Category starter list (trimmed)  
- [ ] Approve Case WIP metadata and Case # structure  
- [ ] Name Backup Owner  
- [ ] Schedule inventory workshop (hub Keep list + active Case # list)  
- [ ] Draft Home pins (systems + docs ≤ 12)  
- [ ] Set MVP date  

---

## 13. How the SME structure draft was reconciled

| SME draft area | Disposition in v5.0 |
|---|---|
| §1 Start Here / quick links / FAQ | Home page |
| §1 My Active Cases | **HRA link** (+ Active WIP view)—not a SharePoint case system |
| §2.1 ER Case Work by Case # | **Case WIP** with exit rules |
| §2.2–2.6 Work folders (arb, training, attorney, CPRA, assignments) | Templates/SOPs in hub; trackers as **lists/tools**; reusable training in Team Ops |
| §3 Personnel Records | **Out of scope** (separate restricted site only if mandated) |
| §4 Tools & Templates / Guides | Forms & Templates + Guides & SOPs (flattened) |
| Org / directories / policies / reference / metrics | Policies + Team Ops & Reference; Metrics Wave 2+ |
| §8 Archive mirroring 1–7 + HRA attachment dump | **Status = Archived** for hub docs; HRA cleanup for stranded finals |

Detail memo (historical): [Proposed-Structure-Analysis.md](Proposed-Structure-Analysis.md). **This plan is authoritative** if anything conflicts.

---

## Document control

| Version | Date | Summary |
|---|---|---|
| 3.0 | — | Problem, principle, early Acuity framing |
| 4.0 | 2026-07-28 | Metrics, triage, IA, governance, sunset |
| 4.1 | 2026-07-29 | WIP vs finals clarification |
| 5.0 | 2026-07-29 | **Reconciled** plan: SME structure map absorbed; Case WIP + hub IA locked; personnel out of scope; phases/DoD/Home/metadata aligned |

**Change rule:** Changes that weaken the 30-second principle, expand hub metadata beyond the small set, reopen writable dual masters, or keep closed case packs permanently in SharePoint require Director acknowledgment.
