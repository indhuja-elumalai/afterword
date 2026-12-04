---
inclusion: always
---

# Product: Afterword

Afterword is a private, encrypted map of everything a person owns (bank accounts, FDs,
insurance, mutual funds, PF, demat). It stays private while the owner is alive and opens
for their chosen nominees only after the death is proven and the nominee is verified.

One-line promise: "Your family will never lose money because nobody knew it existed."

## Users
- **Owner** (alive): adds assets, assigns nominees per asset, fixes nominee gaps, checks in.
- **Nominee** (after death): claims with a Legacy Key, passes checks, sees only assigned
  assets, follows claim playbooks.
- **Reviewer** (Afterword staff): approves or rejects death claims. Never sees vault contents.

## Hackathon scope (Kiroween, build by 10 PM IST Dec 4 2026)
In scope:
1. Owner vault: passphrase unlock, add/edit/delete assets manually, encrypted in browser.
2. Nominee gap check (runs in the browser).
3. Nominees + per-asset assignment + Legacy Key generation (printable page).
4. Release protocol, simulated end to end with demo timers:
   Legacy Key -> simulated KYC -> death certificate upload (simulated check) ->
   alive-check window (2 minutes in demo) -> two reviewer approvals -> scoped release.
5. Claim playbooks: RAG over official claim rules for 5 institutions, every step cited.
6. Notification log page showing what would be sent (email/SMS/WhatsApp) at each step.

Out of scope tonight (do not build): statement upload/AI extraction, real KYC, real
emails/SMS, mobile app, payments, accounts for multiple owners beyond the demo.

## Demo data rule
Only invented people and invented account details. Never real financial data.

## Non-negotiables
- The owner's vault is never readable by the server, by nominees before release, or by reviewers.
- Release must require ALL steps. Any failed step stops the claim and is logged.
- If the owner presses "I'm alive" during the window, the claim is cancelled, marked as
  suspected fraud, and all Legacy Keys are voided.
- Afterword shares information; it does not transfer ownership or give legal advice.
