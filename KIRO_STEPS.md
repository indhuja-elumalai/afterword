# Building Afterword in Kiro, start to finish (target: done by 10 PM IST)

## 0. Before you start (10 min)
- Sign in to Kiro with your **personal** account, not an org account.
- Install `uv` (needed for the fetch MCP server): `pip install uv` (or `brew install uv`).
- Have ready: an OpenAI API key, a GitHub account, a Vercel account.

## 1. Set up the repo (10 min)
```bash
mkdir -p ~/Desktop/afterword && cd ~/Desktop/afterword
unzip ~/Downloads/afterword-kiro-start.zip
# put your name in LICENSE
git init && git add . && git commit -m "Kiro steering, spec prompt and sources for Afterword"
```
Create a **public** GitHub repo called `afterword` and push. Don't reuse code from old projects.

## 2. Open it in Kiro (5 min)
1. Kiro -> **Open Folder** -> `~/Desktop/afterword`.
2. Open the Kiro panel (ghost icon). Under **Steering**, check you see product, security, tech, tone.
3. Under **MCP Servers**, check `fetch` is connected (green). If not: install `uv`, then retry.
4. Screenshot this panel (for Devpost).

## 3. Write the spec (20 min)
1. In Kiro chat choose **Spec**.
2. Paste everything below the dashed line in `KIRO_SPEC_PROMPT.md`.
3. Kiro writes `requirements.md` -> read it -> approve (or ask for changes).
4. Then `design.md` -> approve. Then `tasks.md` -> approve.
5. Screenshot each step.
6. Commit: `git add . && git commit -m "Kiro spec: afterword-mvp"`.

## 4. Create the agent hooks (5 min)
In the **Agent Hooks** panel, click + and describe each in plain words:
1. "When a file in `lib/crypto/` is saved, run `npm test` and fix any failing test."
2. "When a file in `rag/` or `lib/rag/` is saved, run `npm run rag:eval` and report the hit rate."
3. "When `tasks.md` changes, update the 'How I used Kiro' section in README.md."
They are saved in `.kiro/hooks/`. Commit them.

## 5. Build task by task (about 3.5 hours)
Open `.kiro/specs/afterword-mvp/tasks.md` and click **Start task** on each, in order.
After each task:
- `npm run dev`, click through what changed. If something breaks, paste the error into Kiro chat.
- `npm test`
- `git add . && git commit -m "Task N: <name>"`

Env setup (during task 1):
- `cp .env.example .env.local`, add your OpenAI key and model.
- Vercel -> your project -> Storage / Marketplace -> **Upstash Redis** -> connect -> copy the URL + token.
- Make RELEASE_SECRET: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`.

MCP proof (during the RAG task): ask Kiro
"Use the fetch tool to open each HTML source in rag/sources.yaml and confirm it covers deceased or nominee claims."
Screenshot the tool calls.

## 6. Timeline
| Time (IST) | Tasks |
|---|---|
| 5:30 – 6:00 | Steps 0–4: repo, spec, hooks |
| 6:00 – 7:00 | Tasks 1–4: setup, crypto, vault, gap check |
| 7:00 – 7:45 | Tasks 5–6: nominees, Legacy Keys, lantern |
| 7:45 – 8:45 | Tasks 7–11: claim flow, alive window, reviewers, release |
| 8:45 – 9:30 | Task 12: RAG playbooks |
| 9:30 – 10:00 | Tasks 13–14: seed, polish, deploy |
| 10:00 – 1:00 | README, video, Devpost write-up, submit |

**If you fall behind at 8:45:** cut the RAG to 3 institutions (SBI, LIC, EPFO). Never cut the release protocol.

## 7. Deploy
Vercel -> Add New Project -> import the GitHub repo -> add every variable from `.env.example`
-> Deploy. Run the whole demo on the live URL once. Put the URL at the top of the README.

## 8. Demo path (for the video)
1. Landing page: "5 checks" visual.
2. Owner: unlock vault -> gap check shows 2 problems -> assign nominees -> print Legacy Key.
3. Nominee (new window): enter Legacy Key -> KYC -> certificate -> alive window counting down.
4. Show the owner "I'm alive" button (optional: run once to show the claim being cancelled).
5. Reviewer console: two approvals.
6. Nominee: sees only their assets + cited claim playbook.
7. 30 seconds in Kiro: spec, steering, MCP calls, hooks.
