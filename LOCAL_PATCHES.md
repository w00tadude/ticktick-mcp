# Local Patches

## ticktick-py: None state values fix (2026-03-15)

**PR**: https://github.com/jen6/ticktick-py/pull/1
**Fork branch**: `w00tadude/ticktick-py@fix/get-by-id-none-state`
**Installed via**: `uv pip install git+https://github.com/w00tadude/ticktick-py.git@fix/get-by-id-none-state`

### Problem

The TickTick API returns `None` for `projectGroups` when a user has no project folders. `sync()` stores this into `state['project_folders']`, causing `get_by_id()` to crash with `TypeError: 'NoneType' object is not iterable` on the full-scan path.

Since `get_by_id()` is called by the task manager for updates, completions, deletions, and moves, **most write operations fail**: update, complete, delete, move, make_subtask.

### Fix

1. `sync()` coalesces None to `[]`
2. `get_by_id`, `get_by_etag`, `get_by_fields`, `delete_from_local_state` skip non-list state values

### When to revert

Once the upstream PR is merged, switch back to the upstream source:
```bash
cd ~/claude/tools/ticktick-mcp-jen6
uv pip install git+https://github.com/jen6/ticktick-py.git@main
```

## MCP server: delete_tasks project_id parameter (2026-03-15)

**File**: `src/ticktick_mcp/tools/task_tools.py`

### Problem

`ticktick_delete_tasks` uses `get_by_id()` to find tasks before deleting. Completed tasks are not in local state, so deleting a completed task returns "not_found".

### Fix

Added optional `project_id` parameter. When a task isn't in local state (e.g. completed), and `project_id` is provided, constructs a minimal `{id, projectId}` dict for the delete API.

## MCP server: update_task wipes omitted fields (2026-03-17)

**File**: `src/ticktick_mcp/tools/task_tools.py`

### Problem

`update_task` sent `task_object.model_dump(mode='json')` (the partial input with defaults like `priority=0`) to the API instead of merging with the existing task. The merge code (`task_obj.update(task_object)`) called `dict.update()` with a Pydantic model and its result was never used for the API call.

Effect: updating only `priority` would wipe `startDate`, `dueDate`, and `reminders` (sent as None/0). Updating only dates would reset priority to 0.

### Fix

Changed to use `model_dump(exclude_unset=True)` to only get explicitly provided fields, merge those into the fetched task dict, and send the merged dict to the API.

## MCP server: create_task drops dates/reminders (2026-03-17)

**File**: `src/ticktick_mcp/tools/task_tools.py`

### Problem

`client.task.builder()` from ticktick-py silently drops fields it doesn't handle (reminders, and sometimes dates/priority/timeZone). Tasks were created without due dates or reminders.

### Fix

After calling `builder()`, explicitly add any missing fields (`startDate`, `dueDate`, `reminders`, `priority`, `timeZone`) to the task dict before passing to `client.task.create()`.

## MCP server: read-after-write verification (2026-03-21)

**File**: `src/ticktick_mcp/tools/task_tools.py`

### Problem

Create and update operations could silently lose fields (as seen in the two bugs above). Agents had no way to detect this - they trusted the MCP response without checking whether the API actually persisted what was sent.

### Fix

Added `_verify_mutation()` helper that compares the API's return value against what was requested:
- **Exact match** for `title`, `content`, `priority`
- **Presence check** (non-None) for `dueDate`, `startDate`, `timeZone`, `reminders`, `repeat`

Integrated into `ticktick_create_task`, `update_task`, and `ticktick_complete_task`. On mismatch, the response includes a `_verification_warnings` list so the agent sees what went wrong.

`ticktick_complete_task` already had a read-after-write check (re-fetches task and verifies status). Updated its warning message to use the same `_verification_warnings` format.
