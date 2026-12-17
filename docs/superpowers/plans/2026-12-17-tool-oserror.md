# Fix: fs tools leak OSError (whippletree-47j)

Bead: whippletree-47j. Tests: `2026-12-17-tool-oserror.tests.md` (same folder).

## Problem

Ergo 1.0 on `bugsinpy/black/2` errored the whole case with `OSError(63, 'File name too long')` after a `grep` call. A model's bad argument should come back to the model as a tool error, not error the case.

## Root cause (reproduced, deterministic)

On Python 3.13, `Path.is_file()`, `is_dir()` and `exists()` swallow only ENOENT / ENOTDIR / EBADF / ELOOP. `ENAMETOOLONG` propagates out of `os.stat`. Each fs tool calls one of these as a pre-check *before* its own `try` block:

- `read_file`: `path.is_file()`
- `list_dir`: `path.is_dir()`
- `grep`: `base.exists()`

`resolve()` does not catch it either: `Path.resolve()` (non-strict) does not stat the final component. A 300-char single-component path raises from all three tools today. The OSError goes up through `loop._dispatch` (catches only `ToolError`), through `run()` and `review()`, to the runner's catch-all, which records the case as errored with no transcript.

## Decision

Catch `OSError` once per fs tool, in `tools/fs.py`, and turn it into `ToolError`. A small wrapper in `build_fs_tools` wraps each of the three tool functions.

- Message: `cannot access path: {e.strerror}` (e.g. `cannot access path: File name too long`). Do not echo the path or `str(e)`: `str(e)` has the absolute checkout path (leaks the harness layout to the model, and a 1500-char path wastes tokens). The model knows what it sent.
- Leave the existing inner `try/except OSError` blocks alone. They give more specific messages (`cannot read X`) and grep's per-file skip is intentional.

Rejected:

- **Catch OSError in `loop._dispatch`.** One spot that covers every future tool, but the loop is role- and tool-agnostic, the message would carry the absolute path, and a broad catch there would also hide real harness I/O bugs as model tool errors. Revisit if a second tool family (sandbox) lands.
- **Catch `Exception` anywhere.** Harness bugs must stay errored cases, not model misses (CLAUDE.md convention).
- **Length check in `resolve()`.** Limits differ by OS and component vs whole path. Asking the OS is simpler and exact.

## Files

- `src/whippletree/tools/fs.py`: add the wrapper, apply it to the three tools.
- `tests/test_fs_tools.py`: tests from the appendix.

## Task 1: guard fs tools against OSError (TDD)

1. Add the tests under "Task 1" in the appendix. Run them: the long-path tests fail with a raw `OSError`.
2. In `fs.py` add:

   ```python
   def _os_errors_as_tool_errors(fn: Callable[[dict], str]) -> Callable[[dict], str]:
       """OSError from a model-supplied path (e.g. ENAMETOOLONG from a stat) is the model's
       bad call, not a harness failure: hand it back as a ToolError."""
   ```

   Use `functools.wraps`. Raise `ToolError(f"cannot access path: {e.strerror or e}") from e`. Wrap `read_file`, `list_dir` and `grep` when building the `Tool`s.
3. Tests pass. Then run `uv run pytest` and `uv run ruff check .`.

Gotchas:

- `ToolError` must still pass through the wrapper untouched. It is not an `OSError` subclass, so a plain `except OSError` is enough. Check this.
- `e.strerror` can be `None` for some OSErrors raised by hand. Hence `or e`.

## Out of scope (file as a separate bead)

Errored cases lose their transcript: `run_review`'s catch-all has no access to `run()`'s local transcript. That is the reason this bug's failing argument is unknown. It is a separate change (the transcript would need to reach the runner on exception) and gets its own bead.

## Verify

- `uv run pytest`, `uv run ruff check .`
- Optional, about $0.10 and non-deterministic: the bead's live repro. Not needed, because the unit test reproduces the bug deterministically.
