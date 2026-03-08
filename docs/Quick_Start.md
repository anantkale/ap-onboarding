# Quick Start: Policy-Driven Autonomous AP Setup

Use this checklist to complete one full onboarding cycle quickly.

## 1) Run the app
1. Open terminal in the project root:
   - `/Users/akale/Projects/my-codex-webapp`
2. Install dependencies:
   - `npm install`
3. Start the app:
   - `npm run dev`
4. Open the local URL shown in terminal (commonly `http://localhost:3000` or next available port).

## 2) Complete a first pass in Onboarding
Go to `/onboarding`.

### Step 1: Onboarding Scope & Setup
- Fill:
  - Company Name
  - Rollout Track
  - ERP/P2P System
  - PO Usage Band
  - AP Team Size
  - Industry Vertical
- Click **Apply Tailoring**.

### Step 2: Policy Inputs & Prefill
- Click **Demo Mode: Auto-load Sample Policy Pack** (fastest), or upload your own files.
- Review **Controller Priority Review** and **Prefill Review Queue**.
- Click **Accept** for valid rows.
- Optional: click **Bulk accept high confidence (>=0.8)**.

### Steps 3–8: Answer and confirm policy questions
- Work through each step.
- For each question, set/adjust value and click **Confirm**.
- If input is missing, use **Assign** or **Assign by Step**.

### Step 9: Review, Activate & Export
- Check section statuses and counts.
- Use **Review missing** where needed.
- Export deliverables:
  - **Export Policy and Controls** (PDF)
  - **View SOP section** and `/sop` exports
- Click **Activate** to open `/inbox` (**Status** page).

## 3) Collaboration flow (optional)
1. Assign any question.
2. Open `/collaboration` to track status.
3. Open responder link and submit a response.
4. In collaboration dashboard, click **Accept** to confirm.

## 4) SOP output
- Go to `/sop`.
- Use:
  - **Save Version**
  - **Download PDF**
  - **Export JSON**

## 5) If something looks wrong
- Confirm required items are **confirmed** (not just prefilled).
- Re-check Step 1 tailoring values (they control what questions are visible).
- See detailed guide: [User_Guide.md](./User_Guide.md)
