# Fix: fs tools leak OSError (whippletree-47j)

Bead: whippletree-47j. Tests: `2026-12-17-tool-oserror.tests.md` (same folder).

Revised after Antigravity review (2026-12-17): the outer wrapper is replaced by moving the pre-checks into the existing `try` blocks; added the `OverflowError` leak in `grep`, the parent-directory `EACCES` trigger, and a Linux-safe long path.

## Problem

Ergo 1.0 on `bugsinpy/black/2` errored the whole case with `OSError(63, 'File name too long')` after a `grep` call. A model's bad argument should come back to the model as a tool error, not error the case.

## Root cause (reproduced, deterministic)

On Python 3.13, `Path.is_file()`, `is_dir()` and `exists()` swallow only ENOENT / ENOTDIR / EBADF / ELOOP. Any other `os.stat` error propagates. Each fs tool runs one of these as a pre-check *before* its existing `try/except OSError`:

- `read_file`: `path.is_file()`
- `list_dir`: `path.is_dir()`
- `grep`: `base.exists()`, then `base.is_file()`

`resolve()` does not catch it: non-strict `Path.resolve()` does not stat the final component. Two triggers are verified, both leaking from all three tools:

- `ENAMETOOLONG`: a path component over NAME_MAX (255), or a whole path over PATH_MAX (1024 on macOS, 4096 on Linux).
- `EACCES`: a path under a mode-000 directory (e.g. `d/f.txt` where `d` is `chmod 0`). Existing tests only lock the leaf itself, which the inner `try` already handles.

A separate, also verified leak: `grep` compiles the model's pattern catching only `re.error`, but a huge repeat count (`a{9999999999999}`) raises `OverflowError`.

Any of these goes up through `loop._dispatch` (catches only `ToolError`) to the runner's catch-all, which records the case as errored with no transcript.

## Decision

Fix it in `tools/fs.py`, inside each tool, by moving the pre-checks into the `try/except OSError` blocks the tools already have. No new helper.

- Messages keep the existing shape and echo the model's path `rel`, like every other fs `ToolError`: `cannot read {rel}: {e.strerror}`, `cannot list {rel}: {e.strerror}`. For `grep`'s `exists()`/`is_file()` pre-check, use `cannot access {rel}: {e.strerror}`. Never format `str(e)`: it contains the absolute checkout path. Tool output is already capped at 20 KB, so a long echoed `rel` is fine.
- `grep`: `except (re.error, OverflowError)` around `re.compile`, same `bad regex: {e}` message (the `OverflowError` text has no path in it).
- The "not a file / not a directory / not found" `ToolError`s raised inside the `try` are not `OSError`s, so they pass through unchanged.

Rejected:

- **Catch OSError in `loop._dispatch`.** The loop is role- and tool-agnostic, the message would carry the absolute path, and it would also hide real harness I/O failures as model tool errors (CLAUDE.md: harness failures are errored, not model misses).
- **Outer wrapper per tool** (first draft). It duplicated the existing `try` blocks, flattened specific messages to `cannot access path`, would have caught an `OSError` from resolving the harness's own checkout root, and its `or e` fallback leaked the absolute path.
- **Length check in `resolve()`.** Limits differ by OS and by component vs whole path, and it would miss `EACCES`. Asking the OS is exact.

Out of scope, noted: `resolve()`'s `invalid path: {e}` formats `str(e)`, which for an `OSError` includes the checkout path. It predates this bug and rarely fires. Not fixed here.

## Files

- `src/whippletree/tools/fs.py`: restructure the three tool bodies as above.
- `tests/test_fs_tools.py`: tests from the appendix.

## Task 1: fs tools turn every stat/regex failure into ToolError (TDD)

1. Add the tests under "Task 1" in the appendix. Run them: the long-path, locked-parent and overflow tests fail with raw `OSError` / `PermissionError` / `OverflowError`.
2. In `fs.py`:
   - `read_file`: put `if not path.is_file(): raise ToolError(...)` inside the existing `try` that reads the file. The `except OSError` gives `cannot read {rel}: {e.strerror}`.
   - `list_dir`: put the `is_dir()` check inside the existing `try`. `except OSError` gives `cannot list {rel}: {e.strerror}`.
   - `grep`: wrap the `exists()` check and the `is_file()` branch decision in a `try/except OSError` giving `cannot access {rel}: {e.strerror}`. Leave the `rglob` `try` and the per-file skip loop as they are. Change `except re.error` to `except (re.error, OverflowError)`.
3. Tests pass. Then run `uv run pytest` and `uv run ruff check .`. Existing message tests (`not a file`, `cannot read locked.txt: Permission denied`, `cannot list d: Permission denied`) must still pass unchanged.

Gotchas:

- Keep the `start`/`end` argument parsing out of the `try` in `read_file`, or a `ToolError` raised after the read changes nothing. It does no harm either way. Simplest is a `try` covering only `is_file()` plus `read_text()`.
- Mode-000 tests are meaningless when run as root. The existing tests don't guard for that, so follow them. Restore the mode in `finally` / fixture teardown so tmp cleanup works.

## Out of scope (separate bead)

Errored cases lose their transcript: `run_review`'s catch-all has no access to `run()`'s local transcript. That is why this bug's failing argument is unknown. File it as its own bead.

## Verify

- `uv run pytest`, `uv run ruff check .`
- Optional, about $0.10 and non-deterministic: the bead's live repro. Not needed: the unit tests reproduce the bug deterministically.
