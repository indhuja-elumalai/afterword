---
inclusion: always
---

# Security rules (apply to every task)

## Never store
- Passwords, PINs, OTPs, card numbers, CVVs.
- Full account/policy/folio numbers. Store and show **last 4 digits only**.
- Aadhaar numbers.
- The owner's passphrase or vault key on the server, in logs, or in localStorage.
- Uploaded death certificates after the simulated check (store only a SHA-256 hash + filename).

## Encryption (hackathon version, browser WebCrypto only, no custom crypto)
- Vault key: derived from the owner's passphrase with PBKDF2-SHA256, 600,000 iterations,
  random 16-byte salt. (Production will move to Argon2id + passkeys.)
- Vault data: AES-256-GCM, random 12-byte IV per write. Server stores ciphertext + IV + salt only.
- Legacy Key: 16 random bytes, shown to the owner as Crockford Base32 in 4-char groups.
- Per-nominee release bundle: JSON of ONLY the assets assigned to that nominee,
  encrypted in the browser with AES-256-GCM using a key from HKDF-SHA256(LegacyKey, info "afterword-bundle").
- Key verifier: SHA-256(HKDF-SHA256(LegacyKey, info "afterword-verifier")). Server stores
  only this to check a nominee holds the right key.
- Outer layer: the server wraps each bundle again with AES-256-GCM using RELEASE_SECRET
  from env. This stands in for AWS KMS in production. Only `lib/server/release.ts` may
  unwrap, and only when the claim state is `approved`.
- Rebuild all bundles whenever assets or assignments change.

## Release protocol state machine
`open -> key_verified -> kyc_passed -> death_verified -> alive_window -> in_review -> approved -> released`
plus terminal states `rejected` and `cancelled_by_owner`.
- Transitions only move forward, one step at a time, validated on the server.
- 5 wrong Legacy Key attempts lock the claim and log a security event.
- `in_review -> approved` needs two DIFFERENT reviewer approvals.
- Every transition writes an audit event (actor, action, claimId, timestamp, previous hash).

## Code rules
- Validate every API input with zod. Never trust the client for claim state.
- No secrets in the repo. Read secrets from env only. Keep `.env.example` up to date.
- Never log request bodies, vault ciphertext, or Legacy Keys.
- Crypto code lives in `lib/crypto/` and must have unit tests (encrypt/decrypt round trip,
  wrong key fails, tampered ciphertext fails).
