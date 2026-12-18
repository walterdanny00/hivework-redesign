# Session 201 — Hivework

2026-12-11. Code commits `4c57efc`, `077e7d0`, `4631568`, `08c152b`, `3d9eccc`. Described in Section 234 of `roadmap.md`.

> **Standing rule (top of `roadmap.md`).** Grep the roadmap before proposing any test; an item logged as "not built" may have shipped in a later section, so grep the feature name across the whole roadmap first; list **every** use of a flag, type or message before changing it; narrowest patch; `tsc` and `git diff --stat` before commit; deliver the **complete** `roadmap.md`, never a section-only file. The owner asked again that every session read the roadmap properly.

## Focus
Mainnet readiness, the first item of Section 233's plan, built as a **separate Mainnet stack** (owner's decision): new Supabase project, new Render backend and signing service, new Vercel frontend. The Testnet stack stays as the test environment.

## Starting-state check
Reported and matching: HEAD `399b0bd`, then `545aeba`, `94b700c`; 82 untracked; no drift between the docs repos; `roadmap.md` 11757 lines.

## Done
- **Sweep (read):** `VITE_PI_SANDBOX` drives the frontend (`usePi.ts` 9; `Pi.init` at `main.tsx` 12 and `usePi.ts` 71); the backend uses `PI_API_URL_BASE` and `PI_API_KEY` and has no wallet code; payouts go through `signing-service` (`PI_HORIZON_URL` default is the testnet address; encrypted seed; caps 100 per payout, 1000 per day by default); backend CORS is hardcoded to two origins (Section 184) and needs the Mainnet one.
- **Mainnet database:** schema-only dump of the Testnet project, bootstrap SQL built with a hardening block, run on the new project `hivework-mainnet` in one transaction; verified 12 tables, RLS on every table, no `anon`/`authenticated` grants, `service_role` full access. No rows yet.
- **Mainnet frontend:** Vercel project `hivework-mainnet`, `VITE_PI_SANDBOX=false`, placeholder `VITE_BACKEND_URL`, live at `https://hivework-mainnet.vercel.app`.
- **Public pages:** `/privacy` and `/terms` (outside the login gate), linked from Onboarding; a "Your data" section in Settings (data requests through Contact Support). Policy statements checked against the schema and the code; "no advertising" removed (Pi ads planned); Telegram forwarding and the app wallet's role stated; the support alert includes the username and a request stores page path and browser details.
- **Pi Develop:** Mainnet app "Hivework" exists; wallet application form read (reason text of 171 characters chosen, URLs above); Domain step reached (URL `https://hivework-mainnet.vercel.app`, Self Hosted).

## Decisions
Separate Mainnet stack; no custom domain for now (free `vercel.app` address); description reused from the Testnet app; Pi ads to be integrated later (policy needs an ads section then).

## Open (Section 234 has the full list and the reasons)
Domain step and validation key file (Mainnet key kept outside `public`, copied by the Mainnet project's build command; `ls public` and `cat vercel.json` not yet returned); wallet application submission and the wallet secret (never paste it in chat); rest of the Mainnet checklist and the slow Ecosystem Listing; Render services (one region for both; Singapore likely, unchecked); backend and signing environment variables; Mainnet Horizon address; CORS origin; `work-submissions` bucket in the new project; the 50 MB Free-plan cap against the 150 MB video limit (Section 96's test still owed); real `VITE_BACKEND_URL` and redeploy; owner's account and `is_admin` in the new database; ads section in the policy; logo, previews, demo video, KYC; entering the app on the Hackathon page before Jan 5, 2027.

## Not verified
That `patch201f.py` (gates `/settings` behind login) was run; which Telegram wording is live; the app-wallet sentence against the payment code; whether the wallet form was submitted; Vercel Hobby terms for a commercial app; Render's regions; the new database under the real backend.

## Files touched
Code: `LegalPage.tsx`, `Privacy.tsx`, `Terms.tsx`, `App.tsx`, `Onboarding.tsx`, `Settings.tsx`. Docs: `roadmap.md` (Section 234, complete file); `sessions/session-201.md`.

## Next session
Start with `cd ~/Piwork && git pull && git --no-pager log --oneline -6` (HEAD should be `3d9eccc` or a docs commit after it; then `08c152b`, `4631568`, `077e7d0`, `4c57efc`), `git status --short | wc -l` (re-read; backups `.bak201a` to `.bak201f` are untracked), then `cd ~/hivework-redesign && git pull`, then `diff -rq ~/Piwork/hivework-redesign/ ~/hivework-redesign/ --exclude=.git`, then `wc -l ~/Piwork/hivework-redesign/roadmap.md` (compare with the delivered file). Read the standing rule at the top of `roadmap.md` and Section 234. Then: (1) check whether `patch201f.py` was run (`grep -n "settings" frontend/src/App.tsx`); (2) the Domain step in Pi Develop: send `ls public` and `cat vercel.json` from `~/Piwork/frontend`, paste the validation key the Portal shows (a public value), and build the key file patch; (3) the wallet application; (4) the Render services.

Termux notes: start every command block with `cd ~/Piwork`; passwords only at a hidden `read -s` prompt; patch scripts live in `~` outside the repos; use `git --no-pager`.
