# Session 202 — Hivework

2026-12-23 and 2026-12-24. Code commits `69bb182`, `2b41a40`, `f4ad103`. Described in Section 235 of `roadmap.md`.

> **Standing rule (top of `roadmap.md`).** Grep the roadmap before proposing any test; an item logged as "not built" may have shipped in a later section, so grep the feature name across the whole roadmap first; list **every** use of a flag, type or message before changing it; narrowest patch; `tsc` and `git diff --stat` before commit; deliver the **complete** `roadmap.md`, never a section-only file. The owner asked again that every session read the roadmap properly.

## Focus
The open list of Section 234: Domain step, wallet applications, Render services, then listing assets for the Pi Next hackathon (final submission January 5, 2027, 23:59 PST).

## Starting-state check
Not run this session; the roadmap was read from the uploaded file (11808 lines before, **11851** after Section 235).

## Done
- **Domain verified (owner's report):** Mainnet validation key kept in `frontend/mainnet/validation-key.txt`, copied to `dist` only by the Mainnet Vercel project's build command; the Testnet site still serves its own key.
- **Mainnet API key** issued and kept in `~/.mainnet_pi_key` (never pasted in chat).
- **App wallet application** (outgoing) submitted as Individual, no extra usernames: pending review. **Incoming multisig application** submitted: signers are the owner's two own wallets at 5 points each plus a Pi-added 1-point entry (identity unconfirmed); both signers consented in the Pi wallet's notification corner; waiting on Core Team review.
- **Mainnet backend live** on a new Free Render account at `https://hivework-3d02.onrender.com` (Singapore): `/api/health` 200 with the Mainnet origin allowed, unknown origin 500, `/api/jobs/feed` 200; log clean. CORS patched (`69bb182`).
- **Frontend wired:** `VITE_BACKEND_URL` points at it (bundle checked); Pi authentication works on Mainnet in the Pi Browser (owner); Testnet badge gone; cron-job.org keep-warm job created.
- **Mainnet Horizon** `https://api.mainnet.minepi.com` reports passphrase "Pi Network".
- **Branding:** logo mark (three honeycomb cells, violet, no gold), favicons, preview image, Open Graph and Twitter tags (`2b41a40`, `f4ad103`); app icon uploaded in Pi Develop (needs exactly 1024 by 1024). Shared link preview works.
- **Pi Develop checklist:** PiNet Active (`hivework9017.pinet.com`); Pi Sign-In, Ecosystem Listing and Ads not set up. Registered for Pi Next (owner).

## Decisions
Two signers at 5 points each, no third wallet; separate Render account plus cron-job.org for Mainnet; keep the app's violet, no gold; keep the Secret type on `VITE_BACKEND_URL` (Config could not be selected); keep building dispute chat, reviewer delegation and others after the Mainnet items; no spending before a hackathon result.

## Open (Section 235 has the full list and the reasons)
Wallet reviews; the Mainnet signing service (Horizon known; needs `ENCRYPTED_SEED` from the approved outgoing wallet via a hidden `read -s` prompt and `WALLET_SEED`, a fresh `SEED_ENCRYPTION_KEY`, and a decision on which Render account hosts it: one account cannot hold two always-on Free services past about January 16); backend signing and Telegram variables, the two live flags and the withdrawal limits; the manual top-up routine from the multisig to the outgoing wallet; owner account and `is_admin` in the Mainnet database, the `work-submissions` bucket, the 50 MB cap against the 150 MB video limit; cron interval record; Discord question about a Testnet payment demo; demo video, description, screenshots and the Pi Next entry; the feature backlog (placeholder sweep, dispute chat, dispute number and search, reviewer delegation last).

## Not verified
Wallet statuses after consent; the 1-point entry's identity and whether weights can change; hackathon acceptance of a Testnet-only or wallet-less entry; the Trademark Guidelines against the logo; what "Fullscreen supported" does; the `/api/jobs/feed` body; backend behaviour without the Telegram variables; the cron interval; `npm audit`'s critical finding.

## Files touched
Code: `backend/src/index.ts`, `frontend/index.html`, `frontend/public/*` assets, `frontend/mainnet/validation-key.txt`. Docs: `roadmap.md` (Section 235, complete file); `sessions/session-202.md`.

## Next session
Start with `cd ~/Piwork && git pull && git --no-pager log --oneline -6` (HEAD should be the session 202 docs commit or later; then `f4ad103`, `2b41a40`, `69bb182`), `git status --short | wc -l` (re-read; the `.bak-s202*` backups are untracked), then `cd ~/hivework-redesign && git pull`, then `diff -rq ~/Piwork/hivework-redesign/ ~/hivework-redesign/ --exclude=.git`, then `wc -l ~/Piwork/hivework-redesign/roadmap.md` (should be 11851). Read the standing rule at the top of `roadmap.md` and Section 235. Then: (1) check both wallet statuses in Pi Develop (Connect App Wallets, Multisig Application Status) and what the Discord said; (2) if the app wallet is approved, build the Mainnet signing service; (3) otherwise the placeholder sweep (`grep -rn -i "demo\|lorem\|sample\|fake\|mock\|dummy\|todo\|fixme\|coming soon\|example\.com" frontend/src --include=*.tsx --include=*.ts | wc -l`, then with `| cut -c1-170`), then dispute chat.

Termux notes: start every command block with `cd ~/Piwork`; passwords and keys only at a hidden `read -s` prompt; never paste a seed, the Mainnet API key, the Supabase secret key or an admin key into chat; patch scripts live in `~` outside the repos; use `git --no-pager`; downloads land in `~/storage/downloads`.
