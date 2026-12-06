---
id: VIEWMD-0112
title: Bump vulnerable dev transitives so pip-audit passes
status: in-progress         # proposed | in-progress | implemented | superseded | rejected
area: [tools, deps]
effort: low               # low | medium | high; required from in-progress onward
created: 2026-12-06
updated: 2026-12-06
accepted_by: George Moses <gmo6nl@gmail.com>
accepted_at: 2026-12-06
commits: []
related: []
supersedes: []
changelog:
reason:
---

# Bump vulnerable dev transitives so pip-audit passes

## Summary

Upgrade the four dev-only transitive packages that `pip-audit` flags (`urllib3`, `msgpack`,
`certifi`, `filelock`) to versions that carry the fixes, so the `pip-audit` step of
`./run-tests.sh` exits 0 again.

## Motivation / problem

`pip-audit` currently reports 45 known vulnerabilities, all in dev-only transitives pulled in by
`pip-audit` itself (via CacheControl and requests). None are in the runtime deps (`rich`,
`wcwidth`). Because `./run-tests.sh` runs `pip-audit`, the gate fails today.

| Package   | Installed  | Fixed in          | Advisories |
|-----------|------------|-------------------|-----------:|
| filelock  | 3.32.2     | 4.2.12 / 4.3.0    | 39 |
| urllib3   | 2.7.0      | 2.8.0             | 3 |
| msgpack   | 1.2.1      | 1.2.3             | 1 |
| certifi   | 2026.7.22  | 2026.10.18        | 1 |

`filelock` is a major-version bump (3.x to 4.x); the others are minor/patch.

## Requirements

1. MUST upgrade `urllib3`, `msgpack`, `certifi` and `filelock` to versions at or above the fixed
   versions in the table above.
2. MUST leave `pip-audit` exiting 0 with no known vulnerabilities in the dev environment.
3. MUST keep `./run-tests.sh` fully green (pytest, ruff incl. `S` rules, pip-audit).
4. MUST NOT change `rich` or `wcwidth` pins or installed versions, nor any runtime behaviour.
5. SHOULD record the new minimum versions somewhere durable (e.g. a floor in the `dev` extra in
   `pyproject.toml`) only if the audit would otherwise regress on a fresh install; since these are
   transitives, prefer no new direct pins if a fresh install already resolves to fixed versions.
6. MUST NOT touch the stale `.venv` editable metadata (viewmd 1.29.0 vs 1.54.2) beyond whatever
   the reinstall naturally does; it is not a dependency problem.

## Outcome

Investigation at start: a fresh worktree `.venv` (VIEWMD-0112's own bootstrap) already resolves
to fixed versions and `./run-tests.sh` is green, including `pip-audit`. The 45 findings came only
from the long-lived main-checkout `.venv`, whose transitives had never been refreshed. Maintainer
chose to fix the environment, not add pins (requirement 5): no `pyproject.toml` change. The main
`.venv` was brought to certifi 2026.11.20, filelock 4.3.3, msgpack 1.2.4, urllib3 2.8.0;
`pip-audit` and `pip check` are clean; `rich` and `wcwidth` unchanged.

## Non-goals

- The `wcwidth` 0.8.2 to 0.9.x bump (needs byte-pinned fixture verification; separate issue).
- Routine minor/patch bumps of other outdated packages (`pytest`, `ruff`, `markdown-it-py`,
  `Pygments`, etc.; separate issue).
- Any change to the `pip-audit` invocation or ignore list.

## Design notes / links

- `docs/SECURITY.md` for the security-lint and audit policy.
- `run-tests.sh` lines 36-39 for how `pip-audit` is invoked.
- Raw audit output from the dependency check:
  `/private/tmp/claude-501/s/072744344388/scratchpad/audit.txt` (session-scoped; may be gone).
- Changelogs for the bumped packages have not been read; check `filelock` 4.x release notes for
  API changes before relying on it, though only `CacheControl` (via `pip-audit`) consumes it.

## Acceptance / verification

- Requirements 1-2: `.venv/bin/python -m pip_audit --progress-spinner off` exits 0; `pip list`
  shows the four packages at or above the fixed versions.
- Requirement 3: `./run-tests.sh` exits 0.
- Requirement 4: `git diff` shows no change to the runtime dependency lines, and `pip list`
  shows `rich` and `wcwidth` unchanged.
- Requirement 5/6: `git diff` of `pyproject.toml` is empty or limited to dev-extra floors.

## Peer review

- **peer-reviewer** (agent), 2026-12-06: APPROVED, no issues found; main-checkout `.venv` and the worktree both pass pip-audit and `./run-tests.sh` (1283 tests), the four packages are at or above the fixed versions, `pyproject.toml` is unchanged, and the no-pins choice for requirement 5 is justified by the passing fresh worktree venv.
- **George Moses** (maintainer), 2026-12-06: approved after seeing the reviewer's findings; said "yes, commit and close this out" (chose option 1: fix the stale environment, no new pins).
