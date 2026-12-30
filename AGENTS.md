# Agent guide — pylonsite workspace

Read this first, then the `AGENTS.md` of the submodule you are working in (kits have
none: use `site-server/docs/client-kits.md`). Each is
short on purpose; follow links only when the task needs them.

## Which repo owns what

| Path | Status | Owns |
|---|---|---|
| `site-server/` | **Source of truth** | Catalog types, compiler, hub/editor, console, kitgen, tests. Almost all code changes land here. See `site-server/AGENTS.md`. |
| `site-<id>-live/` | Client kit (generated) | One client's site data, Guide, Media, Wix pastes. `Runtime/engine/` is the frozen site-server engine (no source). See `site-server/docs/client-kits.md`. |
| `site-keeping-busy-hvac/` | **Frozen archive** | Old HVAC proposal/phase docs and screenshots. Do not edit; tests do not read it. Useful only as a reference for the client process (`docs/README.md`). |
| `site-sants-fitness/` | Placeholder | Will be regenerated as a kit via `site-server/docs/new-site-playbook.md`. Ignore for now. |
| `shared-ui/` | npm package `@pylonsite/shared-ui` | Older template/page system for npm-based sites. Not used by site-server kits. |
| `shared-lint/` | npm package | Prettier/ESLint config used by `./preflight.sh`. |
| `shared-scripts/` | Scripts | Submodule status, service agreement / invoice builders, curstats. |
| `shared-docs/` | Docs | Human onboarding (`getting-started.md`, `KEY-ROTATION.md`). |

Common entry points: new client site → `site-server/docs/new-site-playbook.md`;
"change X" → decide this site vs catalog vs engine with `site-server/docs/making-changes.md`.

**Change requests:** first reply is only the extracted contract (`Kit / surface`, `Must happen`,
`Must not happen`, `Proof`) from the user's words. Do not implement until they say **proceed**.
If a line is missing, ask. Rule: `.cursor/rules/change-contract.mdc`.

## Workspace commands

```bash
./preflight.sh              # prettier + lint all packages, then site-server tests
./preflight.sh --quick      # skip browser e2e
bash shared-scripts/bin/submodules-status.sh   # branch + commit of every submodule
```

Each submodule is its own git repo: commit inside it, then bump the pointer here
only when asked.

## Rules that load on demand

`.cursor/rules/` holds locked visual and architecture calls (catalog-only pages,
visual contracts, zip-check height). They are scoped by file globs and load when you
touch matching files. Keep `site-server/.cursor/rules/` an exact copy of these.

## Don'ts

- Do not edit `site-keeping-busy-hvac/` or anything under a kit's `Runtime/` except
  `Runtime/generated/site/` through the hub. Engine changes reach a kit only via a
  site-server release and a rebuild (see site-server guide).
- Never force-push. Never put credentials in a repo.
- Do not "fix" reserved empty space or one-line status areas listed in the visual rules.
