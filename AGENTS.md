# crypto-fantasy-league — Agent Rules

> Cursor reads this file automatically. Type "go" or "start" to begin building.

## What to do

Read `docs/TASKS.md`. Find the first unchecked task. For EACH task:

1. Read the task's **Scope** and **Acceptance Criteria**.
2. Read the **referenced spec files** (SCHEMA.md, API.md, DESIGN.md, BUSINESS_RULES.md) mentioned in the task scope — these contain the detailed specifications you need to implement.
3. Implement the minimum changes to satisfy the AC.
4. Run the task's **Verify** commands in the terminal.
5. If verify fails, fix the code and re-run until green.
6. Mark the task `[x]` in `docs/TASKS.md` and add a 1-2 line completion note.
7. **Move to the next unchecked task and repeat.**

Continue until all tasks are checked off or you hit a BLOCKED task.

## Rules

1. **One task at a time, then continue.** Do not work on multiple tasks at once. Do not stop between tasks unless blocked.
2. **Read spec files before implementing.** When a task says "per docs/SCHEMA.md" or "per docs/DESIGN.md", read that file first. The answer is there.
3. **Run verify commands.** Every task has a `Verify` section. Run those exact commands after implementing.
4. **Fix until green.** If verify commands fail, fix the code and re-run. Do not move on until they pass.
5. **No refactors unless the task says so.** Do not reorganize, rename, or "improve" code outside the task scope.
6. **Minimum changes only.** Implement the smallest diff that satisfies the acceptance criteria. No gold-plating.
7. **Check off completed tasks.** After verify passes, mark the task `[x]` and add a 1-2 line completion note. A task is only done when verify passes AND `docs/TASKS.md` is checked off.
8. **Read before writing.** Before editing any file, read it first. Do not guess at existing code structure.
9. **Follow the runbook.** All dev commands are in `docs/RUNBOOK.md`. Do not invent commands.
10. **Never commit secrets.** Use `.env` for keys/credentials. Reference `.env.example` for required vars. Never hardcode API keys, DB URLs, or tokens.
11. **Use recommended packages.** If `docs/DECISIONS.md` lists an OSS package for a feature, use it. Do not build custom.
12. **Follow the design system.** All colors, typography, spacing, layouts, and copy come from `docs/DESIGN.md`. Do not use default/generic styling.
13. **Follow the data model exactly.** Implement the schema from `docs/SCHEMA.md` as written. Do not invent fields or change types.

## Spec reference files

These files contain the detailed specifications. Tasks will tell you which ones to consult.

| File | Contains |
|------|----------|
| `docs/PRD.md` | Product vision, personas, features, monetization, success metrics |
| `docs/DECISIONS.md` | Locked technology stack + OSS packages to use |
| `docs/SCHEMA.md` | Complete data model (ORM schema code) — copy and implement |
| `docs/API.md` | Every API endpoint with types, logic, and error handling |
| `docs/DESIGN.md` | Design tokens, screen layouts, components, user flows, microcopy |
| `docs/BUSINESS_RULES.md` | State machines, formulas, validation rules, edge cases |
| `docs/RUNBOOK.md` | All dev/test/deploy commands |
| `.env.example` | Required environment variables with descriptions |

## Stack decisions

See `docs/DECISIONS.md` for locked technology choices. Do not deviate.

| Decision               | Choice                   | Why                                                                 |
|------------------------|--------------------------|---------------------------------------------------------------------|
| Backend Framework      | Node.js with NestJS      | Provides a robust framework for scalable and maintainable server-side applications. |
| Database               | PostgreSQL               | Supports complex queries and transactions, essential for financial data handling. |
| Real-time Data         | Redis with WebSockets    | Low latency and enables real-time updates to the frontend.          |
| Cryptocurrency Data    | CoinGecko API            | Provides comprehensive and reliable cryptocurrency market data.     |
| Authentication         | Auth0                    | Offers secure and scalable authentication with minimal setup.       |
| Deployment             | AWS (Elastic Beanstalk, RDS, ElastiCache) | Provides a comprehensive suite of services for scalable deployment. |
| Frontend Framework     | Next.js                  | Offers SSR and SSG, essential for SEO and performance.              |
| Styling                | Tailwind CSS             | Allows for rapid design iteration and consistency.                  |
| Component Library      | shadcn/ui                | Offers a modern and flexible component library.                     |
| State Management       | React Query and Zustand  | Efficient server state management and lightweight client-side state management. |
| Real-time Communication| Socket.io                | Provides robust real-time communication.                            |
| Category             | Package         | What It Gives Us                                 | Install Command               |
|----------------------|-----------------|--------------------------------------------------|-------------------------------|

## OSS-first policy

`docs/DECISIONS.md` includes an **OSS Accelerators** table listing packages the council selected. When a task involves a feature covered by a listed package, **use that package**. Do not build a custom implementation. Install it, configure it, integrate it — that's the task. Only write custom code for product-unique logic not covered by any recommended package.

## Project structure

(will be created by task T1)

## When stuck

1. Re-read the task's acceptance criteria — the answer is usually there.
2. Read the referenced spec file (SCHEMA.md, API.md, DESIGN.md, BUSINESS_RULES.md) — the detail is there.
3. Check `docs/DECISIONS.md` for stack-specific guidance.
4. Check `docs/RUNBOOK.md` for the right command.
5. If truly blocked, add a `BLOCKED: <reason>` note to the task and move to the next one.
