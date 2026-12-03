---
name: deepnote-runs
description: Use when running a Deepnote notebook, passing run input values, checking run status, listing or auditing run history, debugging a failed or stuck run, reading run snapshot outputs, reading DataFrames that notebook code stored by name, or listing, creating, updating, or deleting recurring notebook schedules through the Deepnote MCP server.
---

# Deepnote Runs And Schedules

Tool arguments, pagination, and the capability boundary are defined in `deepnote-mcp`. Integration structure and usage are in `deepnote-workspace`.

## Execution Workflow

1. Read the notebook first with `get_notebook`.
2. Identify whether the user needs a fresh run, a specific run's status, or run history.
3. If the notebook has inputs and the user supplied values, map them to the exact input `name` fields from `get_notebook` (see Run Inputs).
4. Before starting a run, inspect the notebook for cells that print environment variables, secrets, credentials, or entire configuration objects, and for cells that start servers, send bulk or network requests, write files, call external or production-like systems, or mutate data. Name the risk and get explicit confirmation before running.
5. Use `create_run` by `notebookId`; detached full-notebook execution is the default. Targeted execution updates the live editor session, so do it only when the user asks: set `detached: false` and pass a non-empty unique `blockIds` list. Set `runDependentBlocks: true` only with `blockIds` when downstream blocks should run too.
6. If `create_run` returns an error, report it and stop. Do not call `get_run` unless a run ID was returned. This includes user-facing errors such as workspace or parallel run limits.
7. Poll `get_run` until the run reaches a terminal state or it is clear the run is still in progress, following Snapshot Delivery below.

## Machines

- Detached runs, the default, start a machine of their own. To size one for the workload, call `list_machine_types`, pick an `available` type with enough `vCpus`, `memoryGiB`, or `gpuCount`, and pass its `id` as `machineType` to `create_run`. The project's machine type stays the same.
- Live runs (`detached: false`) use the project machine and start it when it is stopped. Use `get_machine` to check its status and size, `start_machine` to have it ready ahead of time, and `restart_machine` when it is in the `error` status. After a restart, a stop, or an idle shutdown the kernel is fresh, so rerun the blocks that set up the state first.
- To make the project machine bigger or smaller for live work, use `update_machine` with `type`. On a running machine this needs `restart: true`, which clears kernel state, so ask first. A custom machine type only works for projects in its sandbox environment; when the project is in another one, also pass the type's `sandboxEnvironmentId` from `list_machine_types`.
- Read the machine size from `get_machine`, not from code such as `os.cpu_count()`, which reports the host's cores rather than the machine's.

## Run Inputs

`create_run` accepts an optional `inputs` object. Keys must be notebook input names from `get_notebook`, not labels or block IDs. Values must match the input block type:

- Text, textarea, file, date, slider, and single-select inputs use strings. Slider values are numeric strings.
- Checkbox inputs use booleans.
- Multi-select inputs use arrays of strings.
- Date-range inputs use a string or an array of exactly two strings.

If the user gives a label instead of a name, map it to the closest input `name` only when the match is unambiguous; otherwise ask. An undefined input name or a mismatched value type makes Deepnote reject the run with a validation error. Run input values apply to that run only and never change the notebook's saved defaults.

## Notebook Schedules

A schedule is a recurring run configuration, not a run. Use the schedule tools, not `create_run`, to manage it.

1. Resolve the notebook by name or ID, then call `list_schedules`. Use its returned schedule IDs to select the target for an update or deletion. For several same-named or unnamed schedules, disambiguate by timing, timezone, or ID.
2. For creation or a change affecting future execution, read the notebook first and apply the execution risk check above. For input overrides, use the exact notebook input names and value types from Run Inputs. They do not change the saved notebook values.
3. Use `create_schedule` only to add a schedule; it is not an upsert. Use a five-field cron expression and pass the user's intended IANA timezone, or explain that the default is UTC. If a matching schedule already exists, report it rather than creating a duplicate unless the user explicitly wants another. Creating or updating requires an eligible workspace plan and role and permission to schedule the notebook; runs more frequent than hourly require Enterprise. If the workspace allows only one schedule or does not support overrides, report a rejection rather than replacing an existing schedule or dropping inputs.
4. Use `update_schedule` with the selected ID and only the requested fields. When changing one input override, merge the new value into the existing `inputs` map from `list_schedules`, then send the whole map. Omit `inputs` when unchanged. Any update resumes a paused schedule and transfers ownership to the caller, so future runs execute as the caller. If the schedule is paused and the user has not explicitly asked to resume it, explain both effects and confirm before updating. If `updatesNotebook` is true and the update sets non-empty `inputs`, explain that output syncing will stop and confirm unless the user has already asked to disable it. Avoid unchanged updates unless the user wants to resume the schedule or take ownership.
5. Use `delete_schedule` only for the schedule the user wants removed. Deletion is not pausing; the deleted schedule cannot be restored, though a new one can be created. MCP cannot directly pause a schedule or turn output syncing back on. Do not substitute deletion for a request to pause.
6. Report the schedule name (if any), ID, cron, timezone, next run (or pause reason), and whether its runs update notebook outputs. The API can return a computed `nextRunAt` even for a paused schedule; do not present it as an upcoming execution. A null next run means the stored timing cannot be resolved. Report only safe input summaries or input names, not secret values.

New schedules do not update the notebook with their results. At most one schedule of a notebook can sync its outputs, never one with input overrides or in a project with private execution. Setting non-empty overrides stops syncing; removing them does not turn it back on. Output syncing and schedule notifications are configured in Deepnote.

## Run History

Use `list_notebook_runs` for recent runs, failed runs, run history, or anything older than the latest run metadata in `get_notebook`. For short requests, keep the default page size; for audits, page through all results. Use `get_run` only after selecting a specific run that needs detail. For "why did the last run fail?" without a run ID, list recent runs, pick the newest failed run, then call `get_run` for it.

## Snapshot Delivery

This is the single definition of how to handle `get_run` snapshots.

- Omit `snapshotDelivery` for routine status checks. The response then carries `snapshotContent: null` and, when a snapshot exists, a short-lived `snapshotDownloadUrl` to a `.snapshot.deepnote` file. That URL grants access to the snapshot: never paste it into an answer unless the user asks for a download or file handoff, and never fetch it on your own.
- Request `snapshotDelivery: "blocks"` to inspect outputs, summarize results, or diagnose a failure from execution outputs. It returns `snapshotBlocks` with block IDs, types, outputs, and metadata, but no source. Outputs longer than 16,384 characters as JSON are replaced by a notice with `outputHead` and `outputTail`; pass `fullOutputs: true` only when the user needs a long output whole.
- Request `snapshotDelivery: "inline"` only when the full snapshot or block source is needed, such as mapping references visible in the snapshot. Inline snapshots can be large and sensitive: summarize the relevant blocks, outputs, failures, or data shape instead of dumping raw content.
- If the current tool schema does not expose `snapshotDelivery`, use the fields `get_run` returns as they are and do not invent `snapshotContent` or `snapshotDownloadUrl`.
- `get_block` with `includeOutputs: true` returns a block's outputs as the live editor shows them, which live runs update and detached runs never do. Read a detached run's outputs from its snapshot, not from `get_block`.

## Stored DataFrames

Notebook code can store a pandas or polars DataFrame under a name with `store_dataframe(df, '<name>')` from `deepnote_toolkit.artifacts`, so data apps, Streamlit apps, and API callers can page through it without running the notebook. Each store replaces the frame stored before under that name.

- Find the name in the notebook code with `get_notebook` or `get_block`, then read the frame with `get_project_dataframe`. Use it to check that a run stored the frame, or to see the columns and values that code reading it receives, such as a data app page.
- Only runs that can write to the project store a frame: in a run with `detachedRunStorageMode: "readonly"`, `store_dataframe` stores nothing and returns `None`. A block that ends with `store_dataframe(...)` shows the stored frame's reference ID as its result in `get_run` with `snapshotDelivery: "blocks"`. When it matches the `referenceId` that `get_project_dataframe` returns, that run stored the current frame.
- To answer a question about a large frame, such as a total, a count, or the top rows by a value, offer to compute the answer in notebook code and run it with `create_run` and `detachedRunStorageMode: "readonly"` rather than paging through its rows. That run recomputes the frame from current data, so the answer can differ from the stored frame, and `readonly` keeps it from replacing that frame. Otherwise read only the pages the user needs and summarize them, following Sensitive Outputs.
- To read the whole frame, request `pageIndex` 0 to `pageCount - 1` with the same `pageSize`. When `referenceId` changes between pages, or a page below an earlier `pageCount` is out of range, a new frame replaced the stored one: start again at page 0.
- An error can ask for a smaller `pageSize`, for a page over 64 KiB of JSON or one the server can't serve. When reading the whole frame, start again at page 0 with it, since pages of another size start at other rows. When the error says no `pageSize` fits, offer to compute a smaller result in notebook code instead, as above.

## Sensitive Outputs

When snapshot content, download URLs, or errors include sensitive, proprietary, personal, or production-like data, minimize exposure. Summarize the result, shape, quality issues, aggregates, or failure mode instead of dumping raw records, presigned URLs, or long logs.

## Reporting Results

For successful runs, include the notebook name or ID, run ID, status, any input overrides that are safe to mention, and the important result from snapshot blocks or inline content when you requested it. If you only have a download URL, say a snapshot is available without exposing the URL. For failures, include concise error detail and the next fix to try. Prefer one compact run table plus the most important result or first actionable error; do not paste long logs, raw snapshots, or full outputs by default.

| Field | Value |
| --- | --- |
| Notebook | `Notebook name` |
| Run ID | `run-id` |
| Status | `pending`, `running`, `success`, `error`, `internal_error`, or `stopped` |
| Started | `YYYY-MM-DD HH:MM UTC` |
| Completed | `YYYY-MM-DD HH:MM UTC` or `Still running` |
| Inputs | `safe input summary` or `None` |
| Result | `short result summary` |

For failed or stuck runs, use a debugging report:

| Check | Finding |
| --- | --- |
| Run state | `error`, `internal_error`, `stopped`, `pending`, or `running for N minutes` |
| First actionable error | `short error text` |
| Likely cause | `missing input`, `missing file`, `server not listening`, `dependency failure`, or `unknown from MCP` |
| Safe next step | `inspect notebook`, `rerun with inputs`, `start serving notebook`, or `manual Deepnote action needed` |

When inspecting a large snapshot, prefer block delivery and summarize block counts, failed blocks, final outputs, and the first actionable error. Request inline delivery only when the full snapshot or block source is necessary.
