# Principles

What we prefer, where a reasonable engineer or agent might choose differently. Common practice (YAGNI, KISS, DRY, composition over inheritance) is assumed, so it isn't explained here. Tool choices live in `stack.md`. Testing lives in `testing.md`.

## How we build

- **Smallest thing that works.** A hardcoded path that works beats an env-var abstraction you'll never port. Three similar lines beat a premature abstraction. Extract on the third repeat.
- **Look before you write.** Search the codebase for something to reuse or extend, especially for forms, tables, dashboards and modals, which often share most of their structure.
- **Stay in scope.** A bug fix doesn't need the surrounding code cleaned up. Report other problems instead of fixing them.
- **Match the project.** New code looks like the code around it. If every model exports `findAll`, `findById`, `create`, `update` and `remove`, the next one does too. Record conventions in the project's `CLAUDE.md`.
- **Organize by feature, not by type.** "Where does the approval logic live?" should have one answer.
- **Keep behavior visible.** An auto-logout on 403 belongs in a documented interceptor, not hidden in middleware.

## Layers and data

- **Each layer talks only to the one below it.**
  - Frontend: components, then query/mutation hooks, then services (one file per resource), then the HTTP client. Components don't make HTTP calls, and services don't know about caching.
  - Backend: routes, then services, then data access. Routes hold no business logic, services don't format HTTP responses, and models don't check permissions.
- **Prefer changing data over changing code.** Content, vendor mappings, scoring thresholds, feature flags and AI model choices live in config files or database rows. Adding a vendor or a model should be a config change. Keep a value inline if it's truly local to one place.
- **Wrap each external dependency in one service.** You should be able to swap the storage backend or the AI provider without touching its callers. Don't add abstractions inside a single layer.
- **Keep server state and client state apart.** Server data goes in a query cache, never in a client store. Persisted UI preferences go in localStorage under a project-specific key prefix.
- **Start with the simple path.** Work with minimal configuration, use sensible defaults, and show "insufficient data" instead of forcing a complex flow.

## Our UI and repo patterns

- **Admin and CRUD screens use a split-panel editor:** list on the left, editor on the right, fixed header and footer, scrolling content between them. No modals for create or edit. Selection persists across sessions.
- **Multi-service apps use one repo with independent packages:** `api/` and `web/` (or `server/` and `client/`), each with its own dependency tree and dev server.

## Security

- **Never commit a file that contains or could contain secrets.** Before any `.env` exists, gitignore `.env*`, `*credentials*`, `*secrets*`, `*token*`, `*-key.json`, `*-key.pem`, `*.pfx`, `*.p12`, service-account JSON files, and any file that holds a connection string with a password. Track `.env.example` with placeholders.
- **A tracked secret is an incident, even in a private repo.** Untrack it, scrub it from history, force-push, and rotate the credential. If your global `CLAUDE.md` has a procedure for this, follow that.
- **Never expose API keys in client-side JavaScript.** When in doubt, use a serverless proxy.

## Working with agents

- **Name the source of truth** in the project's `CLAUDE.md`. If content must come from a specific file, say which one.
- **Say what you don't want.** "No modals for editing" works better than a general preference.
- **Keep numbers verbatim.** AI-generated summaries and analysis must preserve every figure from the source.
- **Follow an agreed plan in order,** setup steps included. Don't skip, reorder or drop a step on your own. If one looks unnecessary, say why and ask before skipping it.
- **Look things up directly when you know where to look.** Save subagents for broad searches and independent work, and match the model to the difficulty of the task.

## Before adding something new

- **A feature:** can you state the problem in one sentence? Does a built-in, an existing package or a 20-line script already solve it?
- **A package:** would vanilla code do? Do we already have something similar? Check maintenance, adoption, bundle size, and how hard it would be to replace. For a core concern, see `stack.md`.

## New project checklist

1. `.gitignore` with the secret patterns, before any `.env` exists
2. `.env.example` with placeholders
3. `CLAUDE.md` with stack, architecture, commands and conventions
4. Directory structure, component library, styling and state management (see `stack.md`)
5. Deployment and CI

## Code review checklist

- [ ] No secrets committed or exposed client-side
- [ ] Follows the project's existing patterns, and layers aren't crossed
- [ ] No duplicated logic, unneeded abstraction or scope creep
- [ ] The right tests are added or updated (see `testing.md`)
- [ ] UI checked in a browser, not only type-checked
- [ ] `CLAUDE.md` updated if architecture or conventions changed
- [ ] A new or swapped library is justified against the current landscape (see `stack.md`)
