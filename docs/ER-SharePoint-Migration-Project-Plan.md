# Employee Relations Team SharePoint Migration Project Plan

**Version:** 4.1  
**Attributes:** Self-Managed | Low Budget | Findability-First  
**Status:** Ready for SME review  
**Supersedes:** v4.0 (adds WIP vs final lifecycle: HRA for finals; Case WIP replaces analyst personal folders)

---

## Context

This plan reflects the ER team’s situation: documents exist on the shared drive but are hard to find. Previous organization attempts failed due to lack of governance. Director buy-in is in place. One person is building the site with guidance from three ER subject matter experts. **HR Acuity is the system of record for cases. SharePoint is the team’s document and resource hub.**

---

## Principle

Every decision in this plan—the site structure, the metadata, the Home page design, the governance model—is made in service of one goal:

> **The team finds what they need in under 30 seconds, without asking anyone.**

**Operating bias:** Migrate less. Tag better. Sunset the shared drive for migrated content. Keep the model small enough for one person to maintain.

---

## 1. The Problem This Migration Solves

The ER team spends significant time searching for policies, forms, templates, and investigation guides because the shared drive has a disorganized folder structure.

Previous efforts to organize the drive failed because there was no governance or assigned responsibility for maintenance. The drive became an unstructured dumping ground.

**SharePoint is not a folder clone.** Success means documents are findable in seconds through:

- A Home page with direct links to high-frequency documents
- Search that finds content inside documents, not only file names
- Metadata for filtering by document type, status, or category without opening folders
- A simple governance model one person can run quarterly

---

## 2. What Lives Where: SharePoint vs. HR Acuity

**The rule:** HR Acuity owns the **case record and final documents**. SharePoint owns **team resources** and (if adopted) a **controlled work-in-progress (WIP)** area—not a second case system of record.

### 2.0 Current reality (why WIP matters)

Today the team’s pattern is:

| Stage | Where it lives today | Problem |
|---|---|---|
| **Work in progress** | Analyst’s **individual folder** on the shared drive | Invisible to covers/handoffs; inconsistent naming; becomes a personal dump; hard to find; no shared governance |
| **Final / filed** | **HR Acuity** | Correct system of record for the case |

SharePoint migration must **replace personal WIP folders with a team-visible, permissioned WIP pattern**—without turning SharePoint into a permanent case archive that competes with HRA.

**Lifecycle:** Draft/WIP → (review) → **Final uploaded to HR Acuity** → WIP cleaned up or marked Closed/Purged per retention rule.

### 2.1 Decision table

| Content | System | Why |
|---|---|---|
| Case record, notes, and **final** investigation documents | HR Acuity | Case system of record |
| **WIP** drafts for an active case (letters, reports in progress) | SharePoint **Case WIP** library (restricted) *or* remain on shared drive until WIP library exists | Team coverage without a second SoR; not individual folders |
| Blank templates and guides used *during* cases | SharePoint (Forms & Templates / Guides) | Reusable team resources |
| How-to / process aids for using HR Acuity | SharePoint | Process documentation |
| Current policies, forms, templates, investigation guides | SharePoint | Document and resource hub |
| Superseded policies kept for reference | SharePoint Archive (not Home) | Reference only; not active |
| Personal working files unrelated to active case WIP | Do not migrate | Noise; recreate dump |
| Org-wide HR resources owned by another team | Link out or leave with owner | Avoid dual masters |
| Closed-case file packs kept “just in case” after HRA filing | **Not** SharePoint long-term | Dual master; retention risk—HRA is authoritative |

### 2.2 Case WIP rules (if SharePoint hosts WIP)

If leadership approves a Case WIP library (recommended over individual shared-drive folders):

1. **Purpose:** Active drafts only—staging until the final is filed in HR Acuity  
2. **Structure:** One folder (or document set) **per Case #**—not per analyst name  
3. **Permissions:** ER team (or investigator + manager) only; external sharing **off**  
4. **Required WIP metadata (minimal):** Case Number, Owner/Investigator, Case Status (Active / Ready for HRA / Closed-WIP clear)  
5. **Party names:** Prefer Case # as the key; avoid building a searchable employee dossier in metadata if Case # + HRA is enough  
6. **Exit rule:** When the final is in HRA, mark WIP Closed and **delete or short-retain** drafts per agreed retention (e.g., 30–90 days)—do not keep forever  
7. **Home:** Link to HRA for “my cases”; optional link to “Active WIP” view—Home is not a case dashboard of party files  
8. **Do not** migrate historical individual-folder clutter wholesale; triage active cases only

### 2.3 Never treat SharePoint as

- The long-term home for **final** case documents (that is HRA)
- A dump of every historical analyst folder
- A personnel file system (employee files, leave, etc.)
- A place for guest/anonymous sharing of case WIP

If unsure: **finals → HRA; reusable tools → SharePoint hub; active drafts → Case WIP (team), not personal folders.**

---

## 3. Success Metrics and Definition of Done

### 3.1 Success metrics

| Metric | Target | How measured |
|---|---|---|
| Time-to-document | Median under 30 seconds on a fixed set of 10 common retrieval tasks | Timed walkthrough with 2–3 team members at go-live and again after first quarterly review |
| Ask rate | Decline vs. pre-migration baseline | Count of “where is X?” pings to SMEs/builder per month |
| Metadata completeness | ≥ 95% of **active** items have all required fields | Library view / export of required columns |
| Home-page usefulness | Top pinned links drive a large share of opens in months 1–3 | Site usage / file open patterns (light touch) |
| Governance adherence | Quarterly checklist completed on schedule | Checklist dated and filed; count of docs archived or updated |

### 3.2 Definition of Done — MVP go-live

MVP is done when all of the following are true:

1. Site skeleton exists with agreed libraries, permissions, and required metadata columns
2. Home page is live with **8–12** pinned high-frequency links, grouped by task
3. Curated Day-1 corpus (target **50–100** active docs) is migrated, tagged, and searchable
4. Search returns the Home-linked documents by title and (where applicable) in-document text
5. Governance one-pager is published (RACI, intake rule, quarterly checklist)
6. Migrated shared-drive folders for Wave MVP content are set **read-only**
7. SMEs have signed off on the Day-1 corpus and Home links

---

## 4. Content Inventory and Triage

Do **not** lift-and-shift the shared drive. Triage before upload.

### 4.1 Triage categories

| Category | Action | Criteria |
|---|---|---|
| **Keep (active)** | Migrate to SharePoint with required metadata | Current policies, forms, templates, guides in active use |
| **Archive** | Migrate to Archive status/library; not on Home | Superseded but still needed for reference |
| **Do not migrate** | Leave behind or delete per team policy | Drafts, duplicates, personal working files, case artifacts, obsolete clutter |

### 4.2 Inventory steps (before Wave 1)

1. Export or walk shared-drive tree with SMEs (time-boxed)
2. Identify the **top high-frequency documents** for Home (8–12)
3. Build the curated Day-1 list (50–100 Keep items)
4. Flag Archive candidates and Do-not-migrate piles
5. SME sign-off on the Keep list before upload

**Bias:** If a document has no clear owner and no clear audience, it does not migrate.

---

## 5. Information Architecture and Metadata

Design metadata and libraries **before** recreating folders. Prefer shallow structure and views over deep trees.

### 5.1 Libraries (by use, not by year or org chart)

| Library | Purpose |
|---|---|
| **Policies** | Current (and archived) policy documents |
| **Forms & Templates** | Blank forms and reusable templates |
| **Investigation Guides** | How-to guides and investigation resources (no case PII) |
| **Team Ops** | Team processes, onboarding aids, SharePoint/Acuity how-tos |
| **Case WIP** (restricted; optional but recommended) | Active-case drafts only; keyed by Case #; cleared after finals are in HRA |
| **Archive** (optional separate library *or* Status = Archived views) | Superseded *team resource* material—not closed case packs |

Folders inside libraries are allowed only when they reduce noise; they are not the primary navigation model.

### 5.2 Required metadata (keep tiny)

| Field | Type | Values / notes | Required |
|---|---|---|---|
| **Document Type** | Choice | Policy, Form, Template, Guide, Process, Other | Yes |
| **Category** | Choice | Controlled list owned by SMEs (no free text) | Yes |
| **Status** | Choice | Draft, Current, Archived | Yes |
| **Owner** | Person or text | Named content owner (SME or role) | Yes |
| **Review Date** | Date | Next review; drives “Needs review” view | Yes for Current |

Optional later (only if clearly needed): Audience, Related Process.

### 5.3 Standard views

- Current only (Status = Current)
- By Category
- Forms & Templates A–Z
- Needs review (Review Date ≤ today or next 30 days)
- Archived

### 5.4 Search

- Confirm site search returns Day-1 and Home-linked documents
- Add promoted results / bookmarks for the Home high-frequency set where available
- Prefer clear titles and metadata over relying on folder path

---

## 6. Home Page Design

Home is a **findability surface**, not a newsletter or dashboard.

### 6.1 Rules

- Cap pinned links at **8–12**; review every quarter
- Group by **task**, not folder name (examples: Start an investigation, Policies, Forms, Team processes)
- One short sentence of orientation if needed; no competing promo blocks, stats, or secondary marketing content
- Every Home link points to a Current document with complete metadata

### 6.2 Maintenance

Broken or unused pins are removed or replaced at the quarterly review. New pins require SME agreement and displace something else if at the cap.

---

## 7. Permissions and Sharing

ER content is higher stakes than a generic team site.

| Rule | Default |
|---|---|
| Site membership | ER team (and approved HR partners only) |
| External sharing | **Off** |
| Guest / anonymous links | **Not allowed** |
| Restricted libraries | Only if SMEs identify a true need; otherwise keep one permission model |
| Case material | Finals in HRA; active drafts only in Case WIP (not personal folders) |

Permissions changes go through the Builder (or Backup Owner); content owners do not invent ad-hoc sharing.

---

## 8. Delivery Phases

One builder + low budget ⇒ thin MVP, then waves. No big-bang full-drive migration.

### Phase 0 — Foundations

- Confirm Acuity vs SharePoint decision table with Director + SMEs
- Finalize library list, metadata choices, and Category vocabulary
- Stand up site, columns, views, permissions
- Publish governance one-pager draft

### Phase 1 — MVP

- Triage and migrate Day-1 corpus (50–100 docs)
- Build Home (8–12 pins)
- Validate search and timed retrieval sample
- Set migrated shared-drive paths read-only
- SME sign-off → **MVP go-live**

### Phase 2 — Migration waves

- Wave by library/category (e.g., Policies → Forms & Templates → Guides → Team Ops)
- Each wave: triage → migrate → tag → SME sign-off → shared-drive read-only for that slice
- Size waves to SME bandwidth

### Phase 3 — Stabilize

- Complete shared-drive sunset for migrated areas (Section 9)
- Run first quarterly governance checklist
- Adjust Home pins and Category list based on real usage
- Capture lessons; freeze “nice to have” unless it serves the 30-second principle

---

## 9. Shared-Drive Sunset

If the shared drive remains fully writable, findability gains will erode.

1. **Announce** cutover dates per wave (what moves, when write access ends)
2. **Read-only** migrated folders immediately after that wave’s SharePoint sign-off
3. **Overlap** 30–60 days with SharePoint Home as the default entry point
4. **Remove write access** (and eventually retire paths) so there are not two editable masters
5. Leave a short pointer file in the old location: “This content lives on the ER SharePoint Home”

Out of scope for editable dual-run: anything already marked Current in SharePoint.

---

## 10. Governance

Governance exists so the site does not become the next dumping ground.

### 10.1 RACI

| Activity | Builder | Backup Owner | SME content owners | Director |
|---|---|---|---|---|
| Site structure, views, permissions | A/R | R (coverage) | C | I |
| Metadata vocabulary (Category list) | R | C | A/R | I |
| Document accuracy & Review Date | C | C | A/R | I |
| Home pin list | R | C | A/C | I |
| Exceptions / priority conflicts | C | C | C | A |
| Quarterly checklist execution | A/R | R (coverage) | C | I |

**R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed.

**Backup Owner:** Name a coverage person so vacation or turnover does not stall the site. *(Fill name at kickoff.)*

### 10.2 Intake rule

No new document appears in team Current views or on Home unless it has:

- Owner  
- Document Type  
- Status  
- Category  
- Review Date (if Status = Current)

Incomplete items stay Draft or are rejected until complete.

### 10.3 Quarterly checklist (60–90 minutes)

1. Open **Needs review** view; update, archive, or reassign owners
2. Spot-check metadata completeness on active libraries (target ≥ 95%)
3. Fix or replace broken / unused Home pins (stay within 8–12)
4. Confirm Acuity vs SharePoint boundary: finals in HRA; Case WIP holds Active drafts only (no long-term closed case packs)
5. Run Case WIP exit check: Closed/Ready-for-HRA items past retention window deleted or cleared
6. Confirm migrated shared-drive paths remain read-only (including retired personal WIP folders)
7. Note ask-rate themes (“where is X?”) and fix findability gaps
8. Date and file the completed checklist

---

## 11. Risks, Assumptions, and Out of Scope

### 11.1 Risks and mitigations

| Risk | Mitigation |
|---|---|
| Single-builder bottleneck | Named Backup Owner; checklist and IA documented in this repo |
| SME bandwidth delays waves | Small waves; Day-1 corpus capped; no big bang |
| Metadata quality decays | Intake rule; quarterly Needs review view |
| Shared drive stays writable | Sunset path with read-only cutovers per wave |
| Sensitive case content lands in SharePoint | Decision table + never-store list; quarterly boundary check |
| Overbuilding Home / libraries | Cap pins; tiny required field set; principle filter |

### 11.2 Assumptions

- Director sponsorship remains in place
- ER team will use SharePoint as the default for team resources after MVP
- HR Acuity remains system of record for cases
- Tenant allows standard SharePoint team site features needed for metadata and search

### 11.3 Out of scope

- Rebuilding HR Acuity workflows or case storage
- Full historical migration of every shared-drive file
- Custom SPFx development or paid migration tooling (unless later approved)
- Org-wide intranet redesign beyond the ER team hub

---

## 12. Roles and Kickoff Checklist

### 12.1 Roles (fill at kickoff)

| Role | Name |
|---|---|
| Builder | |
| Backup Owner | |
| SME 1 | |
| SME 2 | |
| SME 3 | |
| Director sponsor | |

### 12.2 Kickoff checklist

- [ ] Confirm principle and success metrics with Director + SMEs
- [ ] Approve Acuity vs SharePoint decision table
- [ ] Approve library list and required metadata / Category values
- [ ] Name Backup Owner
- [ ] Schedule inventory workshop (time-boxed)
- [ ] Draft Home pin candidates (8–12)
- [ ] Set target MVP date and Wave 1 category

---

## Document control

| Version | Date | Summary |
|---|---|---|
| 3.0 | — | Prior plan: problem, principle, Acuity vs SharePoint framing |
| 4.0 | 2026-07-28 | Full rewrite: metrics/DoD, triage, edge cases, IA/metadata, Home rules, permissions, phased delivery, shared-drive sunset, governance RACI/intake/checklist, risks |
| 4.1 | 2026-07-29 | Clarifies WIP vs final: finals in HRA; active drafts leave analyst personal folders for a restricted Case WIP library with exit/cleanup rules |

**Change rule:** Changes that weaken the 30-second principle, expand required metadata beyond a small set, or reopen writable dual masters on the shared drive require Director acknowledgment.
