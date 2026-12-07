## Setup
- `make setup` or `pnpm install`
- Copy env files before first run:
  - `cp apps/marketing/.env.example apps/marketing/.env.local`
  - `cp extension/.env.example extension/.env.local`

## Daily development
- `make dev` or `pnpm dev` — marketing + extension
- `pnpm dev:web` — web workspaces only
- `pnpm dev:marketing` — marketing app only on `http://localhost:3000`
- `pnpm dev:extension` — extension only
- `pnpm --dir sanity dev` — Sanity Studio

## Quality checks
- `make check` — lint + typecheck + test
- `make lint`, `make typecheck`, `make test`, `make build`, `make clean`
- `pnpm format` — recursive workspace formatting

## Database
- Hosted Supabase only; do not expect a local Supabase stack
- `make migrate` or `pnpm db:migrate` — push linked migrations
- `make types` or `pnpm db:types` — regenerate `packages/db/src/generated/database.types.ts`
- pgTAP tests under `supabase/tests/` are CI-only

## Extension workflows
- Load Chrome dev build from `extension/.output/chrome-mv3-dev`
- After a fresh install, run `pnpm --dir extension exec wxt prepare` before standalone extension typechecks if WXT virtual types are missing
- `pnpm --dir extension check` — extension CI parity (`typecheck`, `lint`, `format:check`)
- `pnpm --dir extension test` — extension node tests
- `pnpm --dir extension e2e` — Playwright e2e after a production build
- `pnpm --dir extension e2e:ui` — Playwright UI runner after a production build
- `pnpm --dir extension bench:sidepanel-cold-load` — cold-load sidepanel benchmark
- `pnpm --dir extension dev:firefox` — Firefox MV3 dev mode
- `pnpm --dir extension build:firefox` — Firefox MV3 production build to `dist/firefox-mv3/`
- `pnpm --dir extension zip` / `pnpm --dir extension zip:firefox` — packaged extension archives
- `git tag chrome-v<semver> && git push --tags` — trigger extension release workflow

## Legacy / niche workflows
- `pnpm test:e2e` or `pnpm test:e2e:open` — legacy Cypress flow
- `pnpm --dir sanity build`, `pnpm --dir sanity deploy`, `pnpm --dir sanity deploy-graphql` — Sanity release tasks

## Workflow Orchestration

### 1. Plan Node Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy
- Use subagents liberally to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop
- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests - then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

## Task Management
1. **Plan First**: Write plan to `tasks/todo.md` with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review section to `tasks/todo.md`
6. **Capture Lessons**: Update `tasks/lessons.md` after corrections

## Core Principles
- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.
