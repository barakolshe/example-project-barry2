# CLAUDE.md

## Rules

- **Ask before assuming**: When a task is ambiguous, requirements are unclear, or you're unsure about the intended approach, ask clarifying questions before proceeding. Don't guess — it's better to ask than to build the wrong thing.
- **Don't write code unless asked**: Default to investigation and explanation only. Do not write, edit, or commit code unless the user explicitly asks you to. Answer questions, diagnose issues, and propose solutions verbally first.
- **Write tests for code changes**: When you change or add code, add or update tests that cover the new behavior, and make sure the test suite passes before considering the work done.
- **Environment variables**: Never read environment variables (`os.getenv`, `process.env`, etc.) outside of a single central config/env module. Define and validate all configuration in one place and import it everywhere else.
- **Workflow**: At the start of every conversation, pull the latest `dev` branch before doing any work. After completing an implementation, commit the changes automatically, open a PR to `dev`, then merge it. If there are merge conflicts, resolve them first, then merge. ALWAYS pull the remote `dev` into your local `dev` branch immediately after a PR is merged into `dev`, so your local `dev` stays in sync — never skip this after a merge.
- **Merging to main**: Always ask the user for explicit confirmation before merging any PR to `main`.

## Database Migrations

**Never run migrations yourself.** Do not run any command that mutates the remote database schema (e.g. `supabase db push`, or applying SQL DDL directly). Always write the migration SQL to a file and let the user apply it.

**Merge order for PRs with migrations**: Do not block the merge on the migration. Follow the normal workflow — commit, open the PR to `dev`, and merge it. The user applies the database changes afterward. Just call out in the PR/summary that a migration needs to be pushed.

## Tools

- List any project-specific tools, MCP servers, or dashboards available to Claude here.
