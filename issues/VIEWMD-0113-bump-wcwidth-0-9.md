---
id: VIEWMD-0113
title: Bump wcwidth to 0.9.x, verified against the byte-pinned renderer fixtures
status: in-progress         # proposed | in-progress | implemented | superseded | rejected
area: [deps, render]
effort: medium            # low | medium | high; required from in-progress onward
created: 2026-12-06
updated: 2026-12-06
accepted_by: George Moses <gmo6nl@gmail.com>
accepted_at: 2026-12-06
commits: []
related: [VIEWMD-0112, VIEWMD-0114]
supersedes: []
changelog:
reason:
---

# Bump wcwidth to 0.9.x, verified against the byte-pinned renderer fixtures

## Summary

Move the dev/installed `wcwidth` from 0.8.2 to the latest 0.9.x (0.9.6 at time of writing) and
confirm that cell-width computation, and therefore every byte-pinned renderer fixture, is
unchanged, or deliberately update the fixtures and the declared floor if it is not.

## Motivation / problem

`wcwidth` is a runtime dependency (`wcwidth>=0.2` in `pyproject.toml`), so unlike the dev-only
bumps this one reaches users. It is a 0.x series, where a minor bump may change Unicode width
tables (new Unicode version, emoji/ZWJ handling, ambiguous-width rules). viewmd's Mermaid and
table renderers lay out grids by cell width, so a table change can shift output bytes and break
pinned fixtures or, worse, misalign boxes for real users without a fixture noticing. This was
split out of VIEWMD-0112 for exactly that reason.

## Requirements

1. MUST upgrade the installed `wcwidth` to the latest 0.9.x and run `./run-tests.sh` against it.
2. MUST determine whether any renderer fixture or width-dependent test changes under 0.9.x, and
   report which and why.
3. If output changes are correct (width tables genuinely improved), MUST update the affected
   fixtures in the same change and note the behavioural change in `CHANGELOG.md`.
4. If output changes are regressions, MUST NOT bump; instead record the finding and, if useful,
   cap the constraint (e.g. `wcwidth>=0.2,<0.9`) with a reason.
5. MUST keep the declared floor (`>=0.2`) honest: if the code starts relying on a 0.9-only API,
   raise the floor; otherwise leave it.
6. MUST NOT change any other dependency in this issue.

## Outcome

Findings (2026-12-06). No code, fixture or `pyproject.toml` change was needed.

- A fresh worktree `.venv` already resolves `wcwidth` 0.9.6 and `./run-tests.sh` is green on it
  (1283 tests, ruff, pip-audit), so no byte-pinned fixture changes under 0.9.x (req 2). The
  main-checkout `.venv` was on 0.8.2 only because it had never been refreshed; it was upgraded
  in place (only `wcwidth`; `rich` stays 15.0.0) and the gate is green there too.
- Probe of `wcwidth.wcwidth` for every codepoint, 0.8.2 vs 0.9.6: 1027 of ~1.1M differ, all
  consistent with Unicode table updates and none in common text:
  - 990 narrow(1) to wide(2): Tangut/Khitan ideographs (U+18CD6-19191 etc.), Kana Extended-B
    (U+1B123-1B128), and newer emoji (U+1F6D9, 1F7DA, 1FA8B-1FA8D, 1FACC, 1FADD, 1FAEB, 1FAF9-1FAFA).
  - 37 narrow(1) to zero-width(0): newly assigned combining marks (U+5C8-5C9, B53-B54,
    1ADE-1AF0, 10ECB-10ECF, 10EF0-10EF9, 1D127-1D128, 1D250-1D25F, 1D280-1D281).
  - `wcswidth` on 17 probe sequences (ZWJ family, flags, VS15/VS16 incl. the WARNING sign, keycap,
    skin tone, CJK, combining, Devanagari, Thai, box drawing, ambiguous-width, arrows, ctrl
    chars) is identical in both versions.
  The WARNING-sign width (VIEWMD-0060) is unaffected.
- Req 3-4: no regressions found, so no cap. Req 5: viewmd calls only `wcwidth.wcwidth` /
  `wcswidth` (render, interactive pager, mermaid textutil, ER layout, grid canvas), available
  since 0.2, so the `>=0.2` floor stays. Req 6: nothing else changed.
- Not done: the 0.8.2 to 0.9.6 release notes were not read; conclusions rest on the probe and the
  fixtures. Users on older `wcwidth` just see the old table; nothing depends on 0.9.

## Non-goals

- Routine minor/patch bumps of other packages (VIEWMD-0114).
- Reworking how viewmd measures widths, or dropping `wcwidth`.

## Design notes / links

- `pyproject.toml` runtime deps; width-dependent code lives in the renderer and Mermaid modules
  (grep for `wcwidth` / `cell_len` to enumerate call sites before bumping).
- Read the wcwidth 0.8.2 to 0.9.6 release notes before running the tests; they were not read when
  this issue was drafted.
- Compare behaviour on a probe set covering CJK, emoji (incl. ZWJ sequences and variation
  selectors), combining marks and ambiguous-width characters, in addition to the fixtures.

## Acceptance / verification

- Req 1-2: `./run-tests.sh` output under 0.9.x, plus a before/after list of any changed fixtures
  or probe-set widths.
- Req 3-4: `git diff` shows either updated fixtures plus a `CHANGELOG.md` entry, or no bump plus
  the recorded reason (and a cap in `pyproject.toml` if chosen).
- Req 5-6: `git diff` of `pyproject.toml` shows only the intended `wcwidth` line change, if any.

## Peer review

- **peer-reviewer** (agent), 2026-12-06: APPROVED, `./run-tests.sh` green (1283 tests) and wcwidth call sites and the `>=0.2` floor verified. No fixture or `pyproject.toml` change was needed, only the Outcome section changed, and the unread release notes are honestly disclosed.
- **George Moses** (maintainer), 2026-12-06: approved after seeing the reviewer's findings; said "yes, commit and close this out".
