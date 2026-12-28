# Deepnote Plugin for Codex and Claude Code

Use Deepnote from Codex, Claude Code, or other AI agents. This repo serves all Deepnote agent plugins.

The plugin connects the agent to the hosted Deepnote MCP server at `https://deepnote.com/mcp` and ships skills that teach it how to work with Deepnote workspaces, projects, notebooks, integrations, apps, docs, notebook runs, and schedules.

## Install

### Claude Code

```text
/plugin marketplace add deepnote/agent-plugins
/plugin install deepnote@deepnote
```

Then run `/mcp`, choose the Deepnote server, and sign in with OAuth in the browser. OAuth is the only option in Claude Code.

### Codex

```bash
codex plugin marketplace add deepnote/agent-plugins
codex plugin add deepnote@deepnote
```

Then sign in with OAuth:

```bash
codex mcp login deepnote
```

Alternatively, you can use a personal API key instead. Create one in Deepnote under account settings, **API keys**, **Add API key**. Export it in the environment Codex starts from and restart Codex:

```bash
export DEEPNOTE_MCP_TOKEN="<your-deepnote-api-key>"
```

When the variable is set, Codex uses it and skips OAuth. Deepnote API docs: https://deepnote.com/docs/deepnote-api

## What the plugin can do

Through the hosted MCP server the agent can:

- Identify the connected workspace and the caller's access level
- Search projects, notebooks, blocks, and integrations, and list projects, folders, and integrations
- Inspect projects, notebooks, blocks and their current outputs, file inventories, input variables, and last-run metadata
- Create and delete projects, notebooks, and blocks; rename or duplicate notebooks; and update or reorder blocks
- Create, attach, and detach integrations, inspect cached table structure, and map integration usage
- Read and write small text files in a project, copy files between projects, delete files, and generate canonical project or notebook URLs
- Start notebook runs, optionally with input values or on a chosen machine type; read run history, status, errors, and snapshot output; and page through DataFrames that notebooks stored by name
- List, add, update, and remove recurring notebook schedules with their own timing, names, and input values
- Create projects with private outputs on, so each person sees only their own results, or give you a link to turn them on for an existing project
- Choose a project's environment (Docker image), check whether its machine is running and how big it is, start, stop, or restart it, and change its machine type or idle shutdown
- Read Deepnote docs
- Build data apps and Streamlit apps, each in a project of its own

In Claude Code and Codex the agent can also preview a data app's page locally against its real data before pushing it, in its own browser or yours. That needs Node 18 or later.

## Good first prompts

- `Which Deepnote workspace am I connected to?`
- `Search my Deepnote workspace for customer retention notebooks.`
- `Show me what is in this Deepnote project.`
- `Inspect this Deepnote notebook and summarize it.`
- `Duplicate this notebook and rename the copy to Experiment v2.`
- `Move these Deepnote notebook blocks to the top of the notebook.`
- `Run this Deepnote notebook with customer_name set to Acme.`
- `Show me the recent runs for this Deepnote notebook.`
- `Is this project's machine running, and how many vCPUs and how much memory does it have?`
- `Run this notebook on a machine with at least 32 GB of memory.`
- `Show me where this Deepnote integration is used.`
- `Attach my Snowflake integration to this project.`
- `Build a data app that shows weekly signups by country.`
- `Build a Streamlit app for exploring sales by region.`
- `Copy utils/helpers.py from this project into my Sales Analysis project.`
- `List the schedules for this Deepnote notebook.`
- `Schedule this notebook every weekday at 09:00 Europe/Prague.`
- `Look up the Deepnote docs for scheduled notebooks.`

## Local `.deepnote` files

This plugin works with projects in your Deepnote Cloud workspace. To let the agent work on `.deepnote` files in your repository, install the open-source [Deepnote CLI](https://github.com/deepnote/deepnote) and its skill:

```bash
npm install -g @deepnote/cli
deepnote install-skills
```

The agent can then write and run notebooks locally, and use `deepnote sync` or `deepnote open` to move them to and from Deepnote Cloud. The two work together: write a notebook locally, then use this plugin to run it, inspect its runs, or build an app on it in your workspace.

## Repository layout

```text
.agents/plugins/marketplace.json       Codex marketplace
.claude-plugin/marketplace.json        Claude marketplace
plugins/deepnote/
  .codex-plugin/plugin.json            Codex manifest
  .claude-plugin/plugin.json           Claude manifest
  .mcp.json                            Hosted MCP server, shared by all hosts
  README.md                            Listing description for the Claude plugin directory
  skills/                              Agent-facing skills, shared by all hosts
  assets/                              Icon
scripts/detect-deepnote-mcp-drift.sh   Compares the live MCP tools with the skills
```

## Development

Load a checkout in Claude Code for one session without installing anything:

```bash
claude --plugin-dir /path/to/agent-plugins/plugins/deepnote
```

Or install from the checkout. In Claude Code:

```text
/plugin marketplace add /path/to/agent-plugins
/plugin install deepnote@deepnote
```

In Codex:

```bash
codex plugin marketplace add /path/to/agent-plugins
codex plugin add deepnote@deepnote
```

After changing plugin files for local Codex testing, give `plugins/deepnote/.codex-plugin/plugin.json` a fresh `+codex.<cachebuster>` version suffix, rerun `codex plugin add deepnote@deepnote`, and start a new Codex thread. Claude Code picks up skill edits live in sessions started with `--plugin-dir`; manifest and MCP changes need `/reload-plugins` or a restart.

Validate both manifests before opening a pull request:

```bash
claude plugin validate --strict . && claude plugin validate --strict plugins/deepnote
```

Things to know:

- Keep `"type": "http"` in `plugins/deepnote/.mcp.json`. Claude Code silently skips a server entry that has a `url` but no `type`. `bearer_token_env_var` is Codex-only and Claude Code ignores it.
- Bump `version` in both manifests to ship a release. Hosts only update an installed plugin when its version changes.
- A daily GitHub workflow runs the drift script against the hosted server and opens an issue when the server advertises tools the skills do not mention. Document new tools in a skill to close it.

## Troubleshooting

- Codex reports the Deepnote server as needing setup or authentication: run `codex mcp login deepnote`, or confirm `DEEPNOTE_MCP_TOKEN` is set in the environment Codex starts from.
- Claude Code shows the Deepnote server as needing authentication: run `/mcp` and complete the sign-in. If it shows as failed instead, check that no `Authorization` header was added to the plugin's MCP configuration; a header disables OAuth.
- Claude Code lists no Deepnote server at all: check that the entry in `plugins/deepnote/.mcp.json` still has `"type": "http"`.
- Sign-in says the workspace cannot use the MCP connector, or that MCP access is disabled: a workspace admin needs to enable MCP access for that workspace.
- A project, notebook, or integration is missing: the signed-in user, or the API key's creator, needs access to it.
- Creating or editing fails with `Insufficient permissions`: use an editor or admin key, or a user with edit access to the project.
- `update_project` fails with `Insufficient permissions`: publishing a data app needs edit access to the project, and changing its environment or folder needs full access.
- Attaching or detaching an integration returns a conflict: inspect the project because the integration is already in the requested state.
- `copy_file` reports `File already exists`: the target project already has the same path; the tool never overwrites.
- `write_file` wrote to a different path than requested: the path was taken, so a unique path was generated. Ask the agent to overwrite the file if you meant to replace it.
- A Streamlit app remains `starting`: it may be slow or may have failed during startup; check the app logs in Deepnote.
- `update_machine` returns a conflict: the machine is running; pass `restart: true` to restart it on the new type, which clears kernel state.
- A machine type is not available: `list_machine_types` shows why in `unavailableReason`, usually the workspace's plan or its free machine quota.
