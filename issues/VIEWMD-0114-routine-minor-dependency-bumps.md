---
id: VIEWMD-0114
title: Routine minor/patch dependency bumps (dev tooling and transitives)
status: in-progress         # proposed | in-progress | implemented | superseded | rejected
area: [deps, tools]
effort: low               # low | medium | high; required from in-progress onward
created: 2026-12-06
updated: 2026-12-06
accepted_by: George Moses <gmo6nl@gmail.com>
accepted_at: 2026-12-06
commits: []
related: [VIEWMD-0112, VIEWMD-0113]
supersedes: []
changelog:
reason:
---

# Routine minor/patch dependency bumps (dev tooling and transitives)

## Summary

Bring the remaining outdated, non-vulnerable packages in the dev environment up to current,
verifying the gate stays green (notably `ruff`, whose newer versions can change lint findings).

## Motivation / problem

After VIEWMD-0112, `pip list --outdated` still shows these (checked 2026-12-06):

| Package | Installed | Latest | Kind |
|---|---|---|---|
| pytest | 9.1.1 | 9.2.0 | dev, minor |
| ruff | 0.16.1 | 0.17.6 | dev, minor in 0.x |
| markdown-it-py | 4.2.0 | 4.3.0 | runtime transitive (via rich), minor |
| Pygments | 2.20.0 | 2.21.0 | runtime transitive (via rich), minor |
| CacheControl | 0.14.4 | 0.15.0 | dev transitive |
| charset-normalizer | 3.4.9 | 3.5.3 | dev transitive |
| cyclonedx-python-lib | 11.11.0 | 11.14.0 | dev transitive |
| idna | 3.18 | 3.21 | dev transitive |
| iniconfig | 2.3.0 | 2.3.1 | dev transitive, patch |
| packaging | 26.2 | 26.4 | dev transitive |
| pip-api | 0.0.34 | 0.0.35 | dev transitive, patch |
| platformdirs | 4.11.0 | 4.14.9 | dev transitive |
| pluggy | 1.6.0 | 1.7.0 | dev transitive |
| py-serializable | 2.1.0 | 2.2.0 | dev transitive |
| pyparsing | 3.3.2 | 3.3.3 | dev transitive, patch |
| tomli | 2.4.1 | 2.5.0 | dev transitive |
| pip | 26.2.1 | 26.3 | tooling, not a project dep |

None has a known advisory (`pip-audit` is clean). Staying current avoids a large, risky catch-up
later and keeps `ruff`/`pytest` behaviour in step with what contributors get on a fresh install.
`markdown-it-py` and `Pygments` feed the Markdown parsing and syntax highlighting that viewmd
renders, so they are the only ones that can plausibly change user-visible output.

## Requirements

1. MUST upgrade the packages above to current, except `wcwidth` (VIEWMD-0113) and `rich`.
2. MUST keep `./run-tests.sh` green afterwards: pytest, ruff incl. `S` rules, `pip-audit`.
3. If `ruff` 0.17.x introduces new findings, MUST fix them in code or, where a rule is
   deliberately not wanted, configure it with a stated reason; MUST NOT blanket-disable.
4. MUST check that `markdown-it-py`/`Pygments` bumps do not change rendered output (fixtures
   unchanged); if they do, report and update fixtures only when the change is an improvement.
5. SHOULD raise a direct dependency floor in `pyproject.toml` only if the code needs a newer
   API; routine bumps alone MUST NOT add pins.
6. MUST NOT touch `wcwidth` or `rich` versions.

## Non-goals

- `wcwidth` (VIEWMD-0113) and the security fixes (VIEWMD-0112, done).
- Introducing a lockfile or Dependabot/Renovate; that is a separate decision.

## Design notes / links

- `docs/SECURITY.md` for the lint/audit policy; `run-tests.sh` for the gate.
- Environment upgrades are out-of-tree (the `.venv` is untracked), as VIEWMD-0112 found, so the
  durable artifact is mostly the verification record, plus any code/config fixes `ruff` forces.
- Release notes for these versions were not read when drafting; skim ruff's and pytest's first.

## Acceptance / verification

- Req 1-2: `pip list --outdated` shows only `wcwidth` (and possibly `pip`); `./run-tests.sh` exits 0.
- Req 3: `git diff` shows any lint fixes/config with reasons, no blanket disables.
- Req 4: renderer fixtures unchanged in `git diff`.
- Req 5-6: `git diff` of `pyproject.toml` is empty or shows only justified floors.

## Peer review

Left blank until implemented.
