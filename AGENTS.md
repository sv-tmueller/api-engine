# AGENTS.md

Read these project rules before making changes.

## What this repo is

`api-engine` is a personal REST API playground hosted on Vercel at
api.strueller.de. It is a stateless, Postman-like request builder backed
by a serverless proxy. Nothing is persisted.

Deployed on Vercel via the Git integration (push to main triggers
production deploy). Access gating planned via Cloudflare Zero Trust,
consistent with other strueller.de subdomains.

## Tech stack

- Next.js 15 (App Router) + React 19 + TypeScript (strict)
- Tailwind CSS v4 (@theme tokens in app/globals.css)
- ESLint 9 + eslint-config-next

## Design system

Inherited from home-pager (strueller.de). Canonical tokens live in
`app/globals.css` under the `@theme inline` block. Do not diverge from
these tokens:

- Colors: bg #0c0b0a, bg-glow #1a1713, fg #e8eae6, fg-2 #bdb8af,
  muted #8a847a, accent #e8b05a, accent-border #3a3025, border #211e1a
- Fonts: Space Grotesk (display), JetBrains Mono (body/mono)
- Radial gradient glow background on body

## Architecture decisions

- Proxy route (`/api/proxy`): serverless function that forwards requests
  to avoid CORS and allow header manipulation. Browser talks to Vercel,
  Vercel talks to the target API.
- Single-user, no auth. Cloudflare Zero Trust gates access externally.

## Working principles

- Simplicity first, surgical changes, goal-driven execution.
- Think before coding. Explore the codebase before proposing changes.

## Commits

Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`,
`build:`, `ci:`. Imperative mood, lowercase, no period. Body explains
why, not what.

## Writing style

- No em dashes. Use regular hyphens, commas, or parentheses.
- No AI-cliche phrases ("leverage", "robust", "seamless", "comprehensive",
  "elevate", "delve", "it's worth noting", "moreover", "furthermore").
  Plain, direct English. Short sentences.
- Comments only when the why is non-obvious. Do not restate the code.

## Useful commands

```bash
npm install      # install dependencies
npm run dev      # dev server at http://localhost:3000
npm run build    # production build (run before pushing)
npm run lint     # Next.js / ESLint checks
npm run start    # serve the production build
```

## What not to do

- Don't push directly to main. Open a PR.
- Don't commit secrets. Env goes in `.env.local` (gitignored).
- Don't drift from the Tailwind @theme token block in globals.css.
- Don't add auth (single-user, Cloudflare gates access).
- Keep each plan focused on one topic.

In Claude Code invoke `/orchestrai:tm-advisor`. In Codex select
`orchestrai:tm-advisor`. Both hosts use the local flow below. Keep the
project rules, safety gates and checks above. Keep GitHub settings and CI
unchanged.

## Local flow

- Flow: local
- Integration branch: dev
- OrchestrAI workflow: autonomous-v1

Use the installed OrchestrAI workflow for new milestones. Thomas approves
the design once. Run plans in order within each milestone, review and test,
then integrate verified milestones into dev one at a time. Ask Thomas before
releasing the exact pending changes to main through a checked milestone PR
with a merge commit. Never push directly to main. Keep in-flight legacy
plans on their original rules.

Use Superpowers brainstorming, writing-plans and Native executing-plans.
Keep plans to 1 to 3 human hours. Record the starting SHA as `Review base:`.
Commit designs in docs/superpowers/specs/ and plans in docs/superpowers/plans/.
Use the plugin's milestone and plan worktrees.

- Models: the session's model is the higher tier. Dispatch the builder check and the reviewer on it. Dispatch the developer one tier lower (Fable to Opus, Opus to Sonnet). Never dispatch anything on a model above the session's.
- Effort: medium for the session and every sub-agent.
- Developer, reviewer and builder check are general-purpose sub-agents. Never use the agent types named developer or reviewer: they belong to the old flow.
- The developer sub-agent executes the whole plan with superpowers:executing-plans. One developer run per plan, never one per task. More than one developer only for "Parallel groups" that Thomas confirmed in the plan: at most three, disjoint files, one worktree each, merged by the reviewer.
- The developer stops after the last task's ledger line and reports. It does not run the final review, the fix pass, the ledger cleanup or superpowers:finishing-a-development-branch.
- The reviewer may edit. It fixes findings that pass the gate below itself, each with a failing-then-passing test, commits them, and runs the check suite once at the end. It does not refactor, rename, or restyle.
- Wrong direction: if the build does not do what "Done means" asks, or a fix would mean rewriting a task, the reviewer fixes nothing, reports, and stops. Thomas decides.
- The reviewer's report lists every fix with its test, and everything it left alone.
- The final review covers Review base..HEAD only.
- Push the plan branch to origin after each completed task. It is not a shared branch.
- At finish: keep the plan branch and push it. No PR. Do not show the finish menu.
- Before deleting the ledger: append "## Outcome" to the plan file (rulings, deferred minors, not verified) and commit it.
- Read GitHub issues only when Thomas requests inbox triage. Preview, hold uncertain items, and get approval for exact backlog lines before saving. After integration into remote dev, preview eligible numbers and confirm before closing that exact list on a separate request.
- Notes from trying the build live in docs/feedback.md; read it before proposing work.

Read docs/milestones/<id>.md or the legacy docs/milestone.md before
proposing work. Agree whether an idea belongs here, in docs/later.md or
in a new milestone.

Scope rules:

- Every design states "Done means" (a short checklist) and "Not now" (what is left out on purpose).
- Build to "Done means" and stop. Do not improve beyond it.
- Anything noticed on the way that "Done means" does not need goes to docs/later.md as one line and is not worked on in this plan.
- Tests: write the tests "Done means" needs. No tests for cases outside it.
- Docs: write the docs "Done means" needs. Do not correct or extend other docs in this plan; note them in docs/later.md.
- Review Focus in a plan: at most two lines, only for crashes or lost data.
- In the final review, only findings that break "Done means", crash, or lose data enter the fix pass. Everything else goes to docs/later.md. Do not re-grade other findings upward.
- A ruling may narrow the work or keep it the same size. A ruling that would widen it is a stop: report and ask.
- If the same check fails after two fix attempts, stop and report instead of digging.

Commit the design, plan, implementation and
outcome on the plan branch. Run the project's applicable checks. Write
failing tests first for changes to logic. Keep the task ledger local.
If feedback notes do not exist yet, start them with the first trial.
