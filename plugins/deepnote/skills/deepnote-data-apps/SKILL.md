---
name: deepnote-data-apps
description: Use when creating, changing, testing, or publishing a Deepnote data app project, a web page in `_deepnote_static/index.html` backed by one notebook.
---

# Deepnote Data Apps

Tool arguments and the capability boundary are defined in `deepnote-mcp`. Notebook edits follow `deepnote-notebooks`, runs follow `deepnote-runs`, and links follow `deepnote-links`.

A data app project has two parts: the page, a responsive HTML page in `_deepnote_static/index.html` that can load its own CSS, JavaScript, and images from that folder, and one notebook that runs the SQL and Python behind it.

## Creating An App

1. Create the project with `create_project` and `projectType: "data_app"`. It starts with its notebook and a placeholder page, with sharing and viewer API access already on; do not change them. Never add a page to a project of another type or publish one with the Deepnote CLI's `deepnote publish`; those are the legacy static sites.
2. Look for data in the project's integrations and files first, then build a small, polished first version. If nothing fits, use clearly labeled sample data and offer to connect real data, unless the user named specific data: then ask where it is.

## The Notebook

- Keep one short block that computes only the data the page needs and displays it as the notebook's only JSON output:

  ```python
  import json
  from IPython.display import display
  app_data = {'rows': json.loads(df.to_json(orient='records', date_format='iso'))}
  display({'application/json': app_data}, raw=True)
  ```

- Store a DataFrame instead when it is too large for the JSON output, or when the page should show it without waiting for a run. End a block of its own with `store_dataframe(df, '<name>')`, after `from deepnote_toolkit.artifacts import store_dataframe`. The name matches `[A-Za-z0-9_-]{1,128}`, and storing replaces the frame stored before under it.
  - Store it with `create_run` without `detachedRunStorageMode`, which can write to the project, then read that block's output with `get_run` and `snapshotDelivery: "blocks"` and check that `get_project_dataframe` returns the reference ID it shows and the columns, types, and first rows the page needs. Read-only runs, viewers' runs included, return `None` and store nothing.
  - Keep the block in the notebook: running it again, in the editor or with a writable `create_run`, is what refreshes the frame. When the page in Deepnote already reads the frame, store one with renamed, removed, or retyped columns under a new name, so that page keeps working until the new one is pushed.
  - Every viewer sees the frame stored last, whatever their inputs, so keep input-dependent data in the JSON output, and leave stored frames out of it. When the page shows only stored frames, the notebook needs no JSON-output block, no read-only check run, and none of the runs in Testing.
  - Store a SQL result from a SQL block in DataFrame output mode, which holds the whole result. A query preview holds at most 100 rows: create a SQL block with the same query and integration with `create_block`, set a new `deepnote_variable_name` but no `deepnote_return_variable_type` in its `metadata`, and store that variable. Never store `pd.DataFrame(df)` of a query preview, as its `TypeError` suggests; that stores only the preview's rows.

- Queries, heavy computation, credentials, and authenticated calls stay in the notebook. The page only filters, sorts, and charts.
- The app's controls are the notebook's input blocks. Reuse them by name and add only the missing ones.
- For AI-written text, such as a summary of the data, keep an agent block as the last block and ask for that text in its prompt. The page reads it as `agentBlockSummary`.
- The page shows each viewer's own newest successful detached run, or, when the app lets everyone with access see results without running it, the editors' newest one until the viewer runs it, so running blocks in the editor does not change its JSON output. That setting is always on for public and scheduled apps and never with private outputs. After changing the notebook, start a run with `create_run` and `detachedRunStorageMode: "readonly"`, wait until `get_run` with `snapshotDelivery: "blocks"` reports success, and check the JSON output's keys, types, and first rows before wiring the page to it. Changes to the page alone need no new run.

## The Page

- `index.html` can load other files from `_deepnote_static/` by relative path, such as `styles.css`, `app.js`, or `logo.svg`. Keep the app client script and the Tailwind setup below in `index.html`, and move the rest into files of their own when that keeps the page easier to change.
- Keep a local copy of `_deepnote_static/` in a folder of its own. Read each file the page loads or you will change with `read_file` once, unless you wrote it in this conversation; `get_project` lists them. Images that `read_file` cannot read show as broken in the local preview. Edit the files there, and once the page works in the local preview in Testing, push each new or changed file with `write_file` at its path under `_deepnote_static/` and `overwrite: true`. Where you cannot run local commands, write the files with `write_file` directly. When the app existed before this conversation, ask the user before the first push whether to update it in Deepnote, with the preview URL when there is one: pushing overwrites the app for good, and viewers of a published app see the change at once. Once they agree, push later changes they ask for in this conversation without asking again.
- Start the `<head>` of `index.html` with `<script src="https://deepnote.com/static/app-client/v1.js"></script>`, before any other script, and load CDN scripts with `crossorigin="anonymous"`. The script exposes `Deepnote.connect()`, not React components or `DeepnoteApp`.
- Style the page with Tailwind CSS 4.3.3. After the app client script, add the Tailwind browser build, Inter, and the default theme below, then use its colors in classes (`bg-surface`, `text-muted`, `border-border`, `bg-accent`, `text-positive`, ...). Its dark values apply on their own, so don't add `dark:` variants for theme colors. Chart code reads series colors with `getComputedStyle(document.documentElement).getPropertyValue('--color-chart-1')`.

  ```html
  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4.3.3" crossorigin="anonymous"></script>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap">
  <style type="text/tailwindcss">
    @theme static {
      --font-sans: Inter, ui-sans-serif, system-ui, sans-serif;
      --color-surface: #ffffff; --color-surface-subtle: #f8fafc; --color-surface-muted: #edf2f7;
      --color-fg: #334052; --color-muted: #606f85; --color-subtle: #8e9db4;
      --color-border: #dde4ee; --color-border-strong: #c2cddc;
      --color-accent: #146efe; --color-accent-hover: #0a56d0;
      --color-positive: #059669; --color-attention: #aa5413; --color-critical: #e11d48;
      --color-chart-1: #2266d3; --color-chart-2: #cc8bff; --color-chart-3: #0e9384; --color-chart-4: #8dca4c; --color-chart-5: #f9732c;
      --color-chart-6: #c8338a; --color-chart-7: #eec026; --color-chart-8: #61646c; --color-chart-9: #4e2b89; --color-chart-10: #6e7ba4;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --color-surface: #141c2f; --color-surface-subtle: #1a273d; --color-surface-muted: #233149;
        --color-fg: #c2cddc; --color-muted: #8e9db4; --color-subtle: #606f85;
        --color-border: #334052; --color-border-strong: #46566d;
        --color-accent: #498ffe; --color-accent-hover: #79acfe;
        --color-positive: #10b981; --color-attention: #e69a1a; --color-critical: #f43f5e;
      }
    }
    body { @apply bg-surface text-fg text-sm antialiased; }
  </style>
  ```

- By default, make it calm and compact like Deepnote without copying Deepnote's UI: neutral surfaces with one blue accent, 1px borders, `rounded-lg` controls and `rounded-xl` cards, sentence case, solid backgrounds without gradients, no emoji or decorative icons, shadows only on floating elements, and at most one primary button per view. When the user asks for another look or their brand, change the theme and classes freely.
- Connect once with `const deepnote = Deepnote.connect()`, then `const notebook = deepnote.notebook()`, which connects to the project's own notebook. Never write that notebook's ID into the page or its files.
  - On load, render `const {appData, agentBlockSummary, runCreatedAt} = await notebook.appData()` and show `runCreatedAt` as the time of the last update. When the app lets everyone with access see results without running it, a viewer with no run of their own gets the latest results of the app's editors. It throws when the viewer has no run yet, their results expired, or the run has no JSON output: show the message in an empty state with a button that runs the notebook with `{}`.
  - `const {run} = await notebook.run(values, {onProgress})` runs the whole notebook for this viewer. When `run.status === 'success'`, render `await notebook.appData()` again. Run it on submission, or with `{}` from a refresh button when the app has no inputs. Public visitors with **View** access can't run the app, so the call rejects: show its message.
  - Build the form from `await notebook.inputs()`, which returns each input's label, value, min, max, step, and options, so input changes in the notebook reach the app. Never overwrite input variables with hardcoded values. Values are keyed by input name and are strings (sliders too), booleans, or string arrays.
  - `await deepnote.dataframe('<name>', {pageIndex, pageSize})` reads one page of a stored frame and starts no run. It reads only this project's frames: for another app's stored frame, copy the blocks that build it into this notebook. It rejects in a project with private outputs, so keep the data in the JSON output there. `pageIndex` defaults to 0 and `pageSize` to 10, at most 1000. It returns `{referenceId, rowCount, columnCount, pageIndex, pageSize, pageCount, columns, rows}`, where `columns` is `[{name, type, timezone}]` and each row is an array of values in the order of `columns`.
    - `int64` (pandas' default integers) and `decimal` values arrive as strings, dates and timestamps as ISO strings, and missing values as `null` in every type. Convert non-null `int64` and `decimal` values with `Number()` before summing, sorting, or charting, and keep `null` as missing, since `Number(null)` is 0. Keep ID columns as strings, since `Number()` rounds integers beyond `Number.MAX_SAFE_INTEGER`.
    - Page through it in a table, or load only the pages a view needs. When `referenceId` changes between pages, a new frame replaced the stored one: start again from page 0. When a page after page 0 rejects, read page 0 again: a different `referenceId` means a new frame, possibly with fewer pages, replaced it, so start again from there; otherwise show the error.
    - Load it on page load without waiting for `notebook.appData()`, which rejects for a viewer who has no run yet. A page that shows only stored frames calls neither `notebook.appData()` nor `notebook.run()`, so every viewer sees the table.
- Show loading, empty, and error states, prevent duplicate submissions, and handle rejected calls, missing results, and `run.error`. When a failed run has no error text, show its status and point to run history.
- Lay out dashboards as a title with one line of context, filters, a row of key numbers, one to three main charts, then a detail table. Format numbers and dates for reading, and label units.
- To show another app's data, connect to that app's notebook with `deepnote.notebook('<its notebook ID>')` instead of copying its queries. Find the ID with `search`, check its JSON output with a read-only run, and do not change that notebook. Its keys can change, so show an error state when they are missing.
- Never put API keys, tokens, `.env` contents, or other secrets in the page or its files.

## Testing

Test a changed-input submission with `create_run`, its `inputs`, and `detachedRunStorageMode: "readonly"`, then read it with `get_run` and `snapshotDelivery: "blocks"`. When it fails, inspect its status and output and fix the cause; when it is still pending after several checks, point to run history without claiming the flow works. Finish with a run using `{}` and check that it succeeds, since, when the app lets everyone with access see results without running it, they see the latest editor run until they run it themselves. Delete scratch blocks when done.

Preview the page locally before pushing it, against the same API and data it gets in Deepnote:

1. Mint a viewer token with `create_data_app_token` for the project. Pass it only on the command line; never write it into files or answers.
2. Run `node scripts/app-dev.mjs <folder with index.html> --token <token> --api-origin <apiOrigin> --project-id <projectId> --notebook-id <notebookId>` in the background, with the script from this skill's directory, where `<projectId>` is the project ID passed to `create_data_app_token` in step 1. Leave out `--notebook-id` when `notebookId` is null. Have the same background command kill it after 15 minutes, for example after `sleep 900`, so previews do not pile up; the token expires then anyway. It needs Node 18 or later. It serves the page embedded the way Deepnote does, prints the preview URL, and logs files the page asks for that do not exist.
3. With a browser tool, open the preview URL. The bar above the page says whether the app connected to Deepnote and lists its errors. Look at the page and try the inputs; runs started there are real runs. Fix the files and reload until the bar shows no errors. When it stops, mint a new token and start it again.
4. Without a browser tool, give the user the preview URL, ask them to open it, and say that you did not check the page yourself.
5. Push the new and changed files, after asking the user first when the app existed before this conversation, and leave the preview running so the user can open it until it is killed after 15 minutes. Stop it sooner when the user asks, or before starting another preview on the same port. When the user still wants it after it stops, mint a new token and start it again.

A client that cannot run local commands, such as ChatGPT or claude.ai, cannot load the page: say the page itself was not checked and ask the user to open it. Do not install browser tools in the notebook to check it.

## Publishing

Published and public are different settings. Published lets people with access to the project open the app; public lets anyone with its link open it, without a Deepnote account. A new data app is unpublished, so only the project's editors can open it. Publish it only when the user asks, with `update_project` and `dataApp.published: true`; `false` makes it editor-only again and ends public access for good: publishing it again doesn't bring it back. MCP and the API can't make an app public or see whether it is: when the user asks for that, tell them a project admin can turn on **Anyone with a link to this app** in the Share menu in Deepnote, with View to show results or Execute to also let visitors run it. People are invited from the Share menu too, not through MCP. MCP also can't see or change **Let everyone with access see results without running the app**, which editors find under **General** in the project's settings sidebar.

## Reporting

Report the project and whether the app is published, and describe the work as changes to the app. MCP can't tell whether the app is public, so don't say either way. End with the links as two options, labeled with where each one runs:

1. Deepnote (cloud): the app URL from `dataApp.url` in `get_project`. Never construct it. When the changes were not pushed, say the app in Deepnote is unchanged instead.
2. Local preview (this computer only): the preview URL and the time it stops, while a preview is running.
