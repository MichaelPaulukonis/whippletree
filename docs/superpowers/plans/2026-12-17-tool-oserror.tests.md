# Tests for 2026-12-17-tool-oserror.md

Revised after Antigravity review (2026-12-17).

## Task 1

Append to `tests/test_fs_tools.py` (uses the existing `tools` fixture). Add `import errno`, `import os`, `import re` at the top.

```python
TOO_LONG = re.escape(os.strerror(errno.ENAMETOOLONG))

LONG_PATHS = [
    "a" * 300,           # one component over NAME_MAX (255)
    "b/" * 2500 + "c",   # 5001 chars: whole path over PATH_MAX on macOS (1024) and Linux (4096)
]

FS_CALLS = [("read_file", {}), ("list_dir", {}), ("grep", {"pattern": "x"})]


@pytest.mark.parametrize("path", LONG_PATHS)
@pytest.mark.parametrize("name, extra", FS_CALLS)
def test_overlong_path_is_tool_error_not_oserror(tools, name, extra, path):
    with pytest.raises(ToolError, match=TOO_LONG):
        tools[name].fn({"path": path, **extra})


@pytest.mark.parametrize("name, extra", FS_CALLS)
def test_oserror_message_does_not_leak_checkout_path(tools, tmp_path, name, extra):
    with pytest.raises(ToolError) as exc:
        tools[name].fn({"path": "a" * 300, **extra})
    assert str(tmp_path.resolve()) not in str(exc.value)


@pytest.fixture
def locked_parent(tmp_path):
    """d/f.txt with d at mode 000: stat on anything under d fails with EACCES."""
    (tmp_path / "d").mkdir()
    (tmp_path / "d" / "f.txt").write_text("x\n")
    (tmp_path / "d").chmod(0)
    yield {t.name: t for t in build_fs_tools(ToolEnv(tmp_path))}
    (tmp_path / "d").chmod(0o755)


@pytest.mark.parametrize(
    "name, args",
    [
        ("read_file", {"path": "d/f.txt"}),
        ("list_dir", {"path": "d/sub"}),
        ("grep", {"pattern": "x", "path": "d/f.txt"}),
    ],
)
def test_path_under_unreadable_dir_is_tool_error(locked_parent, name, args):
    with pytest.raises(ToolError, match="Permission denied"):
        locked_parent[name].fn(args)


def test_grep_huge_repeat_count_is_tool_error(tools):
    with pytest.raises(ToolError, match="bad regex"):
        tools["grep"].fn({"pattern": "a{9999999999999}"})
```

Existing tests that must keep passing unchanged (they pin that the pre-checks still raise their own messages from inside the `try`): `test_read_missing_file_is_tool_error`, `test_read_file_unreadable_is_tool_error`, `test_list_dir_unreadable_dir_is_tool_error`.
