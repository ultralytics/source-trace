# AGENTS.md

`source-trace` reports lines of code shared between two Git repositories.

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
pip install -e .                                          # only dependency: gitpython; there are no tests or test CI
python source/run_repo.py                                 # needs the editable install (imports `source`); configure via the constants at the top first
uvx --from ultralytics-actions ultralytics-actions-format # format.yml's exact Ruff, docstring, Prettier (needs npm) and codespell pass
```

`requires-python >=3.8`. CI is only `format.yml` (with lychee link checks) and `cla.yml`; nothing runs the tool.

## Where to look

- `source/run_repo.py`: everything. Configured by module constants (`SOURCE_REPO`, `DEST_REPO`, `SUFFIXES`, `IGNORE_START`, `IGNORE_LINES`), not CLI flags. `main()` runs `clone_repository()` → `extract_file_contents()` → `compare_repos()` → `calculate_statistics()` and returns `(copied_lines, stats)`.
- `source/__init__.py`: `__version__` and `ROOT` only. Not published (no release workflow); leave `__version__` alone.
- `README.md` and `docs/README.md` both document the constants; keep them in sync with `run_repo.py`.

## Pitfalls

- Clones go to `<repo root>/github.com/<org>/<repo>` (gitignored) and are reused when present, never pulled; delete the directory to refresh.
- Lines are stripped and lowercased before matching, so `IGNORE_START`/`IGNORE_LINES` entries must be lowercase. Matching is set-based per file pair (each distinct line once per pair; lines ≤ 20 chars dropped); `SUFFIXES` filters source files only.
- No Git history is read: no authorship, dates or other provenance beyond the file pair.
