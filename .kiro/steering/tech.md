---
inclusion: always
---

# Tech stack and constraints (hackathon)

- **App:** Next.js (latest stable, App Router) + TypeScript (strict) + Tailwind CSS.
- **Hosting:** Vercel (free). Live URL goes at the top of the README.
- **Storage:** Upstash Redis (free tier, via Vercel Marketplace) using `@upstash/redis`.
  Keys: `vault:{ownerId}`, `nominee:{id}`, `bundle:{nomineeId}`, `claim:{id}`,
  `audit:{claimId}` (list), `notifications` (list). No other database tonight.
- **Validation:** zod for every API route body.
- **Crypto:** WebCrypto only (`crypto.subtle`) in the browser; Node `crypto` on the server
  for the outer RELEASE_SECRET layer. See security.md.
- **AI:** OpenAI API. Chat model from `OPENAI_MODEL`, embeddings `text-embedding-3-small`.
  Wrap the provider in `lib/ai/` so it can be swapped for Amazon Bedrock later.
- **RAG:** official source documents listed in `rag/sources.yaml`.
  - `npm run rag:ingest` -> download each URL, extract text (pdf-parse for PDFs, plain
    HTML-to-text for pages), chunk ~800 tokens with 100 overlap, embed, write `rag/index.json`
    (commit this file so the deployed app needs no ingestion).
  - Retrieval: hybrid = cosine similarity + keyword score, filtered by institution, top 6.
  - Generation: answer ONLY from retrieved chunks; every step ends with a citation [n]
    linking to the source URL. If nothing relevant scores above threshold, say:
    "I couldn't find this in the official rules. Please ask the institution directly."
  - `npm run rag:eval` -> runs `rag/evals/questions.json` and prints retrieval hit rate.
- **Tests:** Vitest. `npm test` must pass before each commit.
- **Demo timers:** `DEMO_ALIVE_WINDOW_SECONDS` (default 120). Demo reviewer access with
  `REVIEWER_CODE` env value (two reviewer identities: reviewer-a, reviewer-b).
- **Keep it small:** no auth provider tonight; a single demo owner with a passphrase.
  No component libraries beyond Tailwind. No ORMs.

## Folder layout
```
app/                 # pages + API routes
  (owner)/vault, nominees, gaps, legacy-keys
  claim/             # nominee claim flow
  review/            # reviewer console
  notifications/     # demo notification log
  api/
lib/crypto/          # browser crypto + tests
lib/server/          # redis, claims state machine, release, audit
lib/ai/              # provider wrapper
lib/rag/             # retrieval + answer generation
rag/                 # sources.yaml, ingest script, index.json, evals/
```
