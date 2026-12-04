# Afterword

**Live demo:** _add Vercel URL here_ · **Video:** _add YouTube link here_

> Your family will never lose money because nobody knew it existed.

Afterword is a private, encrypted map of everything you own: bank accounts, FDs, insurance,
mutual funds, PF. It stays private while you're alive. After you pass away, each person you
chose can open **only the assets you assigned to them**, and only after five checks pass:

1. They hold the **Legacy Key** you gave them.
2. Their identity matches the person you named (KYC; simulated in this demo).
3. Your death certificate is verified (simulated in this demo).
4. You did not answer the **alive-check window**.
5. **Two reviewers** approve.

Then they get a **claim playbook** for each asset: official steps, forms and documents, with
citations to RBI, SBI, HDFC Bank, LIC, EPFO, AMFI and SEBI sources.

> Demo uses invented people and accounts only. Not legal or financial advice.

## Why
India has very large sums sitting unclaimed in banks, insurers and mutual funds, often because
families don't know what existed or who the nominee was. Government portals help find money
after it is lost. Afterword prevents the loss.

## How I used Kiro
_(kept up to date by an agent hook)_

- **Spec-driven development:** `.kiro/specs/afterword-mvp/` (requirements in EARS, design, tasks). Built task by task.
- **Steering docs:** `.kiro/steering/` — `product.md` (scope, non-negotiables), `security.md`
  (what we never store, crypto rules, release state machine), `tech.md` (stack, RAG rules),
  `tone.md` (calm, respectful UI and copy).
- **MCP:** `fetch` server used to read and verify every official source in `rag/sources.yaml`.
- **Agent hooks:** `.kiro/hooks/` — run crypto tests on save; run the RAG eval when `rag/` changes;
  update this section when `tasks.md` changes.

## Security model (demo version)
- Vault encrypted in the browser (WebCrypto, AES-256-GCM). The server stores ciphertext only.
- Each nominee's bundle is locked twice: inner layer by their Legacy Key, outer layer by a
  server secret (stands in for AWS KMS in production). Neither side can open it alone.
- No passwords, full account numbers or Aadhaar numbers are ever stored.

## Run locally
```bash
cp .env.example .env.local   # fill in values
npm install
npm run seed
npm run dev
```

## License
MIT — see [LICENSE](LICENSE).
