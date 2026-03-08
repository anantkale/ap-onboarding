# Admin Troubleshooting

This guide is for admins/implementers running the prototype locally.

## Environment
- Framework: Next.js App Router
- State persistence: browser `localStorage`
- Package manager: npm

## Start/Run checks
1. `npm install`
2. `npm run dev`
3. If default port is busy, Next.js automatically chooses another port.

## Common runtime issues

### 1) Dev server lock error
Symptom:
- `Unable to acquire lock at .next/dev/lock`

Fix:
1. Stop any existing `next dev` processes.
2. Remove stale lock file:
   - `rm -f .next/dev/lock`
3. Run `npm run dev` again.

### 2) Port already in use
Symptom:
- `Port 3000 is in use ... using available port ...`

Fix:
- Use the URL shown by terminal (for example `http://localhost:3002`).

### 3) Font/turbopack module errors
Example:
- `Module not found: Can't resolve '@vercel/turbopack-next/internal/font/google/font'`

Fix path used in this repo context:
1. Stop dev server.
2. Clear Next build artifacts:
   - `rm -rf .next`
3. Reinstall dependencies:
   - `npm install`
4. Start again:
   - `npm run dev`

### 4) Hydration mismatch warnings
Symptom:
- `Hydration failed because the server rendered text didn't match the client`

Checklist:
- Ensure no stale browser state from older builds.
- Hard refresh browser.
- Clear local storage key and retry (see safe reset below).

## Safe reset steps
If local state is inconsistent:
1. Open browser dev tools for the app origin.
2. Remove localStorage key:
   - `policy-driven-ap-onboarding`
3. Refresh the app.
4. Re-run Step 1 and Step 2 demo load if needed.

## Diagnostics
Useful commands:
- Lint check: `npm run lint`
- Production build check: `npm run build`

## Known prototype constraints
- No real backend/API.
- No real email sending.
- Settings page is placeholder only.
- PDF/DOCX extraction is best-effort.

## Escalation guidance
If issues persist, capture and share:
- Terminal output from `npm run dev`
- Browser console errors
- Current step and exact button/action that triggered the issue
