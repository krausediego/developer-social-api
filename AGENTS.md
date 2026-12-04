# AGENTS.md

## Production data: NestJS Observe

This app reports its traces, errors, logs and metrics to [NestJS Observe](https://observe.nestjs.com) through `ObserveModule` in the root module. Its key pair comes from `OBSERVE_APP_KEY` and `OBSERVE_APP_SECRET` in `.env`, which `npx @nestjs/observe link` writes.

When a task depends on how the app behaves in production - an error users hit, a slow endpoint, a failing job, whether a release made things worse - work from that data, not from the code alone:

- The Observe MCP server answers those questions directly: errors with their traces and logs, slow operations, jobs, and what a release changed (`find_regressions`, `diff_release`). It is included on the Pro plan and above. In Claude Code: `claude mcp add observe --transport http https://observe-api.nestjs.com/mcp`, and the client opens a browser to approve. Other clients: https://www.observe.nestjs.com/documentation/mcp
- Without it, the user can open the request or error in the Observe dashboard and click **Copy agent prompt**, which hands over that page's trace, stack and logs as text.


<claude-mem-context>
# Memory Context

# [developer-social-api] recent context, 2026-11-18 10:34pm GMT-3

No previous sessions found.
</claude-mem-context>
## Dependency and script workflow

- When adding, removing, or changing a dependency, run `pnpm install` from this package directory and keep the lockfile in sync.
- When adding or changing a script, run it from this package directory before finishing. Resolve failures where possible; if a required service or configuration is unavailable, report the exact blocker and leave the command ready to rerun.
- If the installed Node.js version is incompatible with a project command, run `nvm use --lts` in that package context and retry the command.
- Run each command from the package that owns its `package.json`; the frontend and backend have separate package directories and lockfiles.
