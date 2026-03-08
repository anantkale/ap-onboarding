# User Guide: Policy-Driven Autonomous AP Setup

## 1) Overview
This app helps AP teams define and confirm AP operating policies through a guided onboarding flow, then generate a policy/SOP-style output for rollout discussions.

Primary use cases in the current prototype:
- Capture AP policy decisions step by step in **Onboarding**.
- Import policy inputs (CSV/doc uploads) and review suggested prefilled answers.
- Assign questions to teammates and accept responses in **Collaboration**.
- Review generated SOP text and export PDF/JSON from **SOP**.
- Activate to **Status** page for a lightweight operational snapshot.

Key terms used in the UI:
- **Step**: One section of the onboarding flow (Step 1 through Step 9).
- **Prefilled**: A suggested answer created from uploaded files or defaults.
- **Confirm**: Marks an answer as accepted/approved.
- **Assign**: Sends a question to a teammate via simulated email/share link.
- **Section status**: `Pending`, `Partial`, or `Complete` for each questionnaire section.

## 2) Roles & Permissions
No formal RBAC is implemented in this prototype.

Practical user personas shown in the UI:
- Controller
- AP Ops
- Procurement
- Treasury
- Tax
- IT/Finance Systems
- Receiving

What this means in practice:
- Any user with app access can edit answers, assign questions, and accept/reject responses.
- “Email sending” is simulated only (copy text / mailto / share link). No outbound email service is integrated.

## 3) Quick Start
See [Quick_Start.md](./Quick_Start.md) for the fastest end-to-end path.

## 4) Navigation & Layout
Global navigation is in the left sidebar:
- `/onboarding` → **Onboarding**
- `/inbox` → **Status**
- `/collaboration` → **Collaboration**
- `/sop` → **SOP**
- `/settings` → **Settings** (placeholder)

Notes:
- Root route (`/`) redirects to `/onboarding`.
- A top bar shows page title/subtitle and a static “Help & Guidance” link.

## 5) Core Workflows

### Workflow A: Run onboarding from start to activation
Goal: Complete the policy onboarding flow and activate the prototype.

Preconditions:
- You can access `/onboarding`.
- Optional: policy files/CSVs are ready.

Steps:
1. In **Step 1: Onboarding Scope & Setup**, enter:
   - `Company Name`
   - `Rollout Track`
   - `ERP/P2P System`
   - `PO Usage Band`
   - `AP Team Size`
   - `Industry Vertical`
2. Click **Apply Tailoring**.
3. In **Step 2: Policy Inputs & Prefill**, upload files (or click **Demo Mode: Auto-load Sample Policy Pack**).
4. Review prefilled items in **Controller Priority Review** and **Prefill Review Queue**.
5. Use **Accept** for valid prefilled answers and **Bulk accept high confidence (>=0.8)** when appropriate.
6. Move through Steps 3–8 and answer/confirm questions.
7. In Step 9, review section statuses and use:
   - **Review missing**
   - **Assign remaining**
   - **View SOP section**
8. Click **Activate** to open `/inbox`.

What success looks like:
- Required questions are mostly/fully confirmed in each relevant section.
- Step 9 shows strong completion counts.
- Activation lands on **Status** page.

Common mistakes and fixes:
- “I cannot see PO matching questions”: in Step 1, `PO Usage Band` may be `none`, which hides PO matching.
- “Lots of answers still Pending”: prefilled answers require explicit **Confirm**.

What this affects:
- Section status chips and counts.
- SOP output content.
- Policy and Controls PDF export content.

---

### Workflow B: Upload and prefill policy data
Goal: Speed up onboarding with imported policy and reference data.

Where: `/onboarding` → Step 2 (**Policy Inputs & Prefill**)

Supported upload types shown in UI:
- `Accounting Policy`
- `AP SOP`
- `Procurement Policy`
- `DoA CSV/XLSX`
- `SOP Config CSV`
- `CoA CSV`
- `Cost Center CSV`
- `Other`

How it works:
1. Select **Upload Type**.
2. Click **Upload file** and pick a file.
3. Check the status message panel (right side of upload controls).
4. Review generated suggestions in **Prefill Review Queue**.
5. Confirm accepted values.

Success indicators:
- Upload message confirms imported/extracted counts.
- Prefilled metrics update (`Prefilled Policies`, `High Confidence`, etc.).

Common issues:
- Parse errors appear as `Upload parse failed: ...` in the Step 2 message panel.
- PDF/DOCX extraction is best-effort in this prototype.

---

### Workflow C: Assign questions and collect responses
Goal: Collect missing inputs from collaborators and confirm results.

Where:
- Assign from question rows in Steps 3–8 or from **Assign by Step**.
- Manage in `/collaboration`.
- Respond via `/collaboration/respond?assignmentId=...&token=...`.

How to assign:
1. Open a question and click **Assign**.
2. Enter assignee details and message.
3. The app generates a shareable responder link and mailto-style content.

How responder flow works:
1. Open responder link.
2. Enter **Your Email**, **Your Answer**, optional **Comment**.
3. Click **Submit response**.

How controller finalizes:
1. In `/collaboration`, filter (all/sent/responded/accepted).
2. Open item with `responded` status.
3. Click **Accept** to confirm the answer, or **Request clarification**.

Success indicators:
- Assignment status transitions: `sent` → `viewed` → `responded` → `accepted`.
- Accepted responses update answer status to confirmed.

Common mistakes:
- Invalid responder URL token causes: `Invalid token. Please use the exact share link.`

What this affects:
- Answer status, source references, and history/audit trail.
- Step completion metrics and SOP completeness.

---

### Workflow D: Generate and export SOP/policy outputs
Goal: Produce review-ready artifacts for implementation discussions.

Where:
- `/sop` page
- Step 9 in `/onboarding`

Options:
- In `/sop`:
  - **Save Version**
  - **Download PDF**
  - **Export JSON**
- In onboarding Step 9:
  - **Export Policy and Controls** (PDF)

Success indicators:
- File downloads complete.
- Saved versions appear in **Saved versions** list on `/sop`.

## 6) Data/Input/Upload Guide

### File formats used by the app
- CSV parsing uses header-based mapping.
- DoA currently reads CSV text path in upload handling.
- Document extraction for PDF/DOCX is prototype best-effort text extraction.

### CSV expectations (from implemented parsers)
- CoA CSV columns:
  - `code`, `name`, `type`, `active` (optional: `parentCode`/`parent_code`)
- Cost Center CSV columns:
  - `id`, `name`, `active`, `ownerEmail`, `ownerName`, `entity`
- SOP Config CSV columns:
  - `policyKey`, `value`, optional `valueType`
- DoA CSV:
  - Parsed as a generic header table and stored into approvals matrix answer.

### Best practices
- Keep headers exactly consistent.
- Use SOP Config CSV for the fastest deterministic prefill.
- Confirm imported values before proceeding.

## 7) Settings & Configuration
`/settings` is currently a placeholder page (no editable production settings yet).

## 8) Exports / Reports / Audit
Available outputs:
- **Export Policy and Controls** (Step 9): PDF focused on controls by section.
- **SOP Download PDF** (`/sop`): full SOP-style text export.
- **SOP Export JSON** (`/sop`): JSON snapshot of generated SOP content.

Auditable data captured in state:
- Answer sources (manual, SOP CSV, document extract, collaboration).
- Answer change history.
- Assignment audit trail.
- SOP saved versions.

## 9) Notifications & Collaboration
Implemented collaboration mechanisms:
- Per-question assignment from onboarding.
- Bulk assignment via **Assign by Step**.
- Simulated share flows:
  - copied email text
  - mailto link format in confirmation alert
  - responder share link with token validation

Not implemented:
- Real email delivery
- External notification integrations

## 10) FAQ & Troubleshooting

### Why can’t I complete a section?
- Only required questions count toward completion.
- `prefilled_needs_confirmation` does **not** count as confirmed.
- Click **Confirm** on accepted answers.

### Why is PO matching missing?
- In Step 1, if `PO Usage Band = none`, PO matching section is hidden by tailoring.

### Why do I see “Invalid token” on responder page?
- The `assignmentId` and `token` in the URL must match exactly.
- Use the exact generated link from assignment action.

### Why are uploads not populating expected fields?
- Header mismatch or unsupported file structure is common.
- Use the app’s expected CSV headers and verify upload type selection.

### How do I reset and retry?
- The app persists in browser localStorage (store key: `policy-driven-ap-onboarding`).
- For a clean reset, clear local storage for this key and reload.

### Where do I find history/sources?
- At question level, use **View sources** and **View history**.

### How do I contact support?
- Prototype placeholder: contact your internal AppZen implementation owner.

## Screenshots
No screenshots are included in this version of the guide.
If needed, add captured images under `docs/images/` and link them here.
