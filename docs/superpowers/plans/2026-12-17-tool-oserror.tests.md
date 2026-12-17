# Tests for 2026-12-17-tool-oserror.md

## Task 1

Append to `tests/test_fs_tools.py` (uses the existing `tools` fixture). Add `import errno, os` at top.

```python
TOO_LONG = os.strerror(errno.ENAMETOOLONG)

LONG_PATHS = [
    "a" * 300,                    # one component over NAME_MAX (255)
    "b/" * 600 + "c",             # whole path over PATH_MAX (1024 on macOS)
]


@pytest.mark.parametrize("path", LONG_PATHS)
@pytest.mark.parametrize(
    "name, extra",
    [("read_file", {}), ("list_dir", {}), ("grep", {"pattern": "x"})],
)
def test_overlong_path_is_tool_error_not_oserror(tools, name, extra, path):
    with pytest.raises(ToolError, match=TOO_LONG):
        tools[name].fn({"path": path, **extra})


def test_oserror_message_does_not_leak_checkout_path(tools, tmp_path):
    with pytest.raises(ToolError) as exc:
        tools["read_file"].fn({"path": "a" * 300})
    assert str(tmp_path.resolve()) not in str(exc.value)
    assert "a" * 300 not in str(exc.value)


def test_guard_keeps_tool_errors_as_they_were(tools):
    with pytest.raises(ToolError, match="not a file"):
        tools["read_file"].fn({"path": "nope.py"})
```

The last test already passes. It is there to pin that the wrapper does not swallow or rewrite `ToolError`. `test_read_missing_file_is_tool_error` covers the same thing, so drop it if it is redundant.
