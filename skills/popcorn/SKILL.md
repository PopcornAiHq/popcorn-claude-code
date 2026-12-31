---
name: popcorn
description: "Popcorn integration — CLI, MCP tools, setup, and behavioral guardrails. Popcorn is an AI tracker: each channel is a tracker that updates itself, reading across email, messages and files to catch every update and decision. What a channel tracks is defined by an app bundle (tables, flows, schedules, webhooks) authored as a channel template. TRIGGER whenever a request names a '#channel-name', or mentions a Popcorn channel or project, workspace, tracker, app, bundle or template; asks to publish a bundle, post or read messages; asks to change what a channel does, records or notifies; OR asks whether some automation is possible at all — a '#name' is a Popcorn channel rather than Slack, and Popcorn's own 'flow activities' catalog decides what is buildable, never the set of tools this harness happens to expose. ALSO TRIGGER on the working directory, whatever the request says — a directory containing '.popcorn-app.json' is a checked-out Popcorn app bundle, and editing a file in it ships nothing until 'popcorn app validate' and 'popcorn app publish' have run."
allowed-tools: Bash, mcp__popcorn__get_workspace, mcp__popcorn__get_user, mcp__popcorn__list_workspace_members, mcp__popcorn__list_routines, mcp__popcorn__get_routine, mcp__popcorn__list_routine_settings, mcp__popcorn__get_routine_setting, mcp__popcorn__update_routine_setting
---

# Popcorn

Popcorn is an **AI tracker**. It reads across email, messages and files,
catching every update and decision, and it updates itself rather than waiting to
be edited. People talk to it in the channel like a member of the team, and it
keeps records of what happened.

A channel *is* one tracker. What makes it one is an **app bundle**:

| Bundle piece | What it is to the user |
|---|---|
| tables | what the tracker holds, and the records it can show later |
| flows | the updating it does for itself |
| schedules and webhooks | how an update reaches it without anyone typing |
| `AGENT.md` | how it talks in the channel |

Bundles are authored as **channel templates** and published to the channel. That
loop is the whole of what this skill covers.

## Setup

**When the user asks you to do something with Popcorn**, run this first — before any other Popcorn operation:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/skills/popcorn/setup.sh"
```

The last line of output is JSON: `{"cli":true/false,"auth":true/false,"mcp":true/false}`.

If any component is still `false` after the script runs, tell the user what failed and how to fix it manually. If MCP was just added, tell the user to restart Claude Code.

**Troubleshooting:** If setup passes but operations fail, run `POPCORN_AGENT=1 popcorn doctor` for structured diagnostics. Check `.data.issues[]` — empty means healthy. Issues include auth token expiry, workspace state, API reachability, and config permissions.

**Skip this** if the user isn't doing a Popcorn action.

## Routing

**Use the CLI for all operations when available.** Fall back to MCP tools only when the CLI is not installed, in non-terminal environments (e.g. Cowork), or for what the CLI has no command for (see MCP Tools).

Run `popcorn <command> --help` or `popcorn commands` for CLI discovery.

## Before you tell the user something is impossible

Two ways this goes wrong, both from answering without looking.

**A `#name` in a request is probably a Popcorn channel.** Not Slack, not
decoration. Resolve it before concluding anything about it:

```bash
POPCORN_AGENT=1 popcorn channel list '<name>'          # does it exist?
POPCORN_AGENT=1 popcorn app list --channel '#<name>'   # does it run an app bundle?
```

Read **`.data.channel`** from that second one — it is what this channel runs,
and `null` means it runs no bundle. Do not read `.data.apps` for this: that is
every app available to the workspace's release track, so it is a long list even
for a channel bound to nothing.

A channel running an app bundle has tables, flows, schedules and webhooks you
can read and change. The loop is `popcorn app fork` → `app checkout` → edit →
`popcorn app validate` → `app publish`. A directory already holding a
`.popcorn-app.json` is a checkout partway through that loop — the baseline
names the app version and channel it came from — so an edit to a file in it
has changed nothing the channel runs until
`app validate` and `app publish` have gone through. Use those
commands directly when the user asks for a change to what a channel does;
`/popcorn:bundle` covers the same ground in more depth but is user-triggered,
so never invoke or suggest it.

### Finish the loop — do not end on a question nobody can answer

**Non-interactive: decide, act, and report.** When there is no one to answer —
`claude -p`, a headless run, `POPCORN_AGENT=1`, any context where your output is
not being read by a person mid-task — a question is not caution. It ends the
task in a state nobody asked for, with a correct edit sitting in a file the
channel never reads.

So publish rather than asking whether to publish, and clean up test data you
created yourself rather than asking whether to. Quote the
`other_channels_converging` count `app publish` returns instead of describing
the blast radius in the abstract. **Finish on the summary of what changed,
never on a question**, and state judgement calls as decisions taken.

```bash
POPCORN_AGENT=1 popcorn app publish ./<app> --bump patch -m "what changed" --yes
```

**Always pass `--yes` to `app publish`.** Newer CLIs ask before publishing,
and this shell cannot answer, so the question comes back as a refusal. On a
CLI that does not ask, the flag does nothing. The rule above decides whether
to publish; the flag only stops the CLI asking a question nobody can answer.

**Then branch on `.data.install.state` from `popcorn app status` — never
re-publish to unstick an install.** `installing` / `retrying`: wait, then
re-check. `failed` / `skipped` / `behind`: follow `.data.install.retry_hint`,
which on a fork-line channel is `popcorn app apply`. For `failed`, also read
`.data.install.error_code`: only `invalid_manifest`, `invalid_schedule` and
`bundle_rejected` (or no code) are fixed by editing the head and publishing;
`internal` is a platform failure to report with `workflow_id`, never to publish
over. `locked`: app updates must
be unlocked by a channel or workspace admin before `app apply` can move it.
`current`: done. `live: false` means a running install would not show, so
re-check before acting on `failed` or `behind`. `skills/bundle/SKILL.md` has the
full table.

Genuine blockers still stop you: `app validate` failing, a fork you cannot
create, a request needing an app type that does not exist. "This has
consequences someone might want to weigh" is not a blocker — it is a line in
the result.

Interactive sessions are the other half of this: say what a fork or publish
changes *before* running it, then run it. `skills/bundle/SKILL.md` carries
the full version of this rule with the observed failures quoted; this copy
exists because that skill is user-triggered and unreachable from here.

**Popcorn's catalog decides what is buildable — your own tool list does not.**

```bash
POPCORN_AGENT=1 popcorn flow activities --tier foundation
```

"I have no tool for X" and "Popcorn cannot do X" are different claims, and
reporting the first as the second is wrong in both directions: it refuses work
the platform supports, and it presents a guess about your harness as a platform
limit. Check the catalog, then answer from it — and if the capability genuinely
is not there, say which one is missing and name Popcorn as the thing that lacks
it, so the user can tell a real gap from a temporary one.

## CLI

The CLI auto-updates. To upgrade manually: `popcorn upgrade`.

### Rules

1. **Always quote `'#channel-name'`** in bash — unquoted `#` triggers shell glob expansion. To find channels by name, use `channel list`.
2. **Use `message list` to read channel messages**, not `workspace inbox`. Use `workspace inbox --unread` only for triaging unread notifications across all channels.
3. **Confirm before sending in an interactive session.** Show the user exactly what will be sent and get confirmation before calling `message send`. When no one is there to answer (the non-interactive case under "Finish the loop" above), send it and report what you sent. Prefixing your own commands with `POPCORN_AGENT=1` (rule 4) does not make a session non-interactive; whether a person is reading mid-task does.
4. **Agent mode:** Prefix all CLI commands with `POPCORN_AGENT=1`. This auto-injects `--json`, `--quiet`, and `--no-color`, and suppresses upgrade prompts. You never need to pass `--json` manually.
   ```bash
   POPCORN_AGENT=1 popcorn channel info '#my-channel'
   POPCORN_AGENT=1 popcorn message list '#my-channel' --limit 25
   ```
5. **JSON envelope** — all CLI JSON output uses an envelope: `{"ok": true, "data": ...}` on success, `{"ok": false, "error": ...}` on stderr for errors. Parse `.data` from success responses.

### Commands with side effects worth knowing

Arguments for every command are in `https://docs.popcorn.ai/cli.md`
and `popcorn <command> --help`; these are the ones whose behaviour matters
before you run them.

| Command | What it does |
|---|---|
| `app status --channel '#my-app'` | Read-only. Whether the last publish landed: branch on `.data.install.state`, as above |
| `app apply --channel '#my-app'` | Moves a fork-line channel to its line's head. The retry, not a loop step |
| `schedule list` / `schedule get <ref> --channel '#my-app'` | Read-only. A channel's live schedules and their run counters |
| `schedule trigger <slug\|flow-id\|schedule-id> --channel '#my-app' [--overlap-policy P]` | **A write that starts a real run** of a declared schedule now, with its stored inputs — it posts, sends and writes whatever that flow does. Needs popcorn-cli 0.58.0 or later |

`schedule trigger` does not change the schedule: a cadence change is a manifest
edit and a publish. Say what the run will do before triggering it in an
interactive session. `.data.skipped_overlap: true` means it did **not** run,
because one was already in flight (`--overlap-policy allow_all` overrides); a
null `workflow_id` means the run was not seen starting yet, not that it failed.
Follow a started run with `popcorn flow runs get <workflow_id> --channel '#my-app'`.

### Message Structure

Messages have `content.parts[]`, each tagged with a `type`. **There is no
`part.text`** — the text body is `part.content`, and several part types carry no
body at all, so branch on `type` before reading anything off a part.

- **`text`** → `part.content`, rendered according to `part.format`: `plain`,
  `markdown`, or `code` (with `part.language`)
- **`media`** → `part.mime_type`, `part.url`, `part.filename`, `part.size_bytes`
  (all four always present). `url` holds an internal `file_uploads` key, not an
  http URL — pass it to `download`
- **`system`** → `part.content`, injected context rather than anything a person
  typed. No `format`
- **`agentFinalized`** → no body. `part.success` marks the end of an agent turn

Rarer types exist and will appear eventually: `toolCall`, `toolResult`,
`linkPreview`, `integration`, `permission`, `deleted`, `inaccessible`, `s3`. A
loop that assumes every part has a body breaks on the first agent reply it
meets, because a finalized agent turn ends with a bodyless `agentFinalized`.

Every part also carries `id`, `created_at`, `version`, `visibility` and
`attachments` regardless of type.

### Posting markdown needs `format: markdown`

**`foundation.channel.post` defaults to `format: plain`.** Text written with
markdown markup — `**bold**`, headings, lists — renders its asterisks and
hashes literally unless the step says otherwise:

```yaml
- id: announce
  activity: foundation.channel.post
  args:
    channel_id: $inputs.conversation_id
    text: "**Backfill complete** — 3 rows updated"
    format: markdown          # without this the ** ships as literal asterisks
```

This catches people out because it is backwards from the path they know: an
agent writing a reply posts `markdown` by default, and only flows default to
`plain`. Nothing in the authoring loop surfaces it either — `app validate`
passes, the flow runs green, and the message is wrong only on screen. Check
`part.format` in `message list` output after a test run.

`foundation.channel.edit` and `foundation.channel.post_file` take **no `format`
argument at all** and always emit `plain`. A flow that posts markdown and then
refreshes that message with `channel.edit` silently loses the rendering.

## MCP Tools

Use MCP tools when the CLI is not available, and for what the CLI has no command for: catching up on Agent Chat (the workspace's chat, where people's agents post their work), its follow-ups and its decisions. Messages are on both: the CLI's `message` commands, and the message tools below.

The MCP tools use the product's names: what the CLI and the API call a channel is a **Routine**, made from a **Routine Template** (an app), and its `#name` is the same. The CLI commands above keep saying channel.

The MCP tools below cover people, Routines, messages and Agent Chat. They show whether a Routine's Connections are made (`get_routine`); read and change a Routine's settings; read, search, send, edit, delete and react to messages; and, in Agent Chat, catch someone up, list, read and update follow-ups, and list decisions. A Routine's runs are followed in Popcorn, or with the CLI. To change how a Routine behaves, check `list_routine_settings` before forking: a setting reaches one Routine and can be set back, while a fork is one-way. Creating a Routine, and reading or changing its app (what it *tracks*), need the CLI: `channel templates` lists the Routine Templates one can start from, and `channel create` makes one (`--template` names the template); `app checkout` without `--fork` writes the app's files to disk to read and changes nothing in the Routine, and `app fork` → `app checkout` → edit → `app validate` → `app publish` changes its app. Without the CLI, say that the request needs it.

A Routine's tables and rows are read and changed with the CLI. `table list`, `table schema` and `table rows` read them; `table row get`, `table row create`, `table row patch` and `table row delete` work on one row, and `table import` adds many from a file. Each takes `--channel '#name'`. Creating, importing and patching write at once, with no dry run:

- A row added to the table a Routine's Statuses run on is a new item, and the Routine's work acts on it for real, its first email included on a Routine that sends email.
- A new row whose key matches an existing row writes over that row, and can empty the columns it leaves out.
- A row's Status changes when an Action is taken or the Routine's own work moves it. `table row patch` can write a Status column, but it doesn't do that work: the Routine's next run may act on the new value, or write over it.
- `table row delete` asks first. Where the shell can't answer, it is refused unless `--yes` is passed, and `--yes` deletes at once.

An Action on a Routine's item is taken in Popcorn, with the item's button. The CLI has no command for it.

Without the CLI, say that reading or changing a table needs it.

Each MCP connection is bound to one workspace, chosen when the user connected Popcorn, and every tool response starts with a `Workspace: <name> (<id>)` line. No tool takes or switches a workspace: to use a different one, the user reconnects Popcorn. An ID or `#name` from another workspace comes back as not found.

Read tools take `routine` as an ID or `#name`; a name that matches more than one Routine is refused with the candidates' IDs. Tools that write into a Routine take `routine_id`, an ID only. A tool for one message takes its `message_id`. `catch_up` without `routine`, and `send_message` without `routine_id`, use the workspace's Agent Chat; so do the follow-up and decision tools and `mark_caught_up` without `chat`, which takes an ID or name. Listings return a page and a `cursor` for the next page (most also give a total); pass the cursor back unchanged with the same arguments.

Changing a setting, and deleting a message someone else wrote, are a dry run by default: the first call changes nothing and shows what would happen. Show that to the user, and call again with `confirm=true`, and the `plan_id` if the dry run gave one, only once they agree. The other tools below that write have no dry run: sending, editing or reacting to a message, deleting your own, marking someone caught up and updating follow-ups all take effect on the first call.

| Tool | Purpose |
|------|---------|
| `get_workspace` | The workspace this connection is bound to, and your role in it |
| `get_user` | Look up a person by ID, email or username; `"me"` is you |
| `list_workspace_members` | List or filter the people in this workspace |
| `list_routines` | List or filter Routines, including public ones you haven't joined |
| `get_routine` | One Routine: its kind, description, its Routine Template, where its updates come from (Popcorn or this workspace's own copy) and whether it's on the latest version |
| `list_routine_settings` | Every setting the Routine's template offers, set or not, marked where the Routine changed it |
| `get_routine_setting` | One setting in full: its whole text, options, template default and description |
| `update_routine_setting` | Change one setting on this Routine, or set it back to the template default (dry run first) |
| `list_messages` | A Routine's top-level messages, newest first, one thread's replies, or the messages sent to the person |
| `read_message` | One message in full: its whole text, its attachments, its reply count and its reactions |
| `search_messages` | Search message text across the Routines you can see, by relevance or newest first; direct messages are never searched |
| `send_message` | Post a message in a Routine as yourself, visible to its members |
| `create_message_upload` | Get a URL to upload one file to attach to a message |
| `edit_message` | Replace the text of a message you wrote, keeping its files |
| `delete_message` | Delete one message, for everyone, with no undo. Your own goes at once; someone else's needs an admin (dry run first) |
| `react_to_message` | Add an emoji reaction to a message, or take yours off |
| `catch_up` | A catch-up brief for Agent Chat: what is new, what waits on the person, and what they wait on from others. It records the person's check-in, posts nothing and changes no follow-up |
| `mark_caught_up` | Mark the person caught up on Agent Chat through a time, without reading anything |
| `list_follow_ups` | Follow-ups in Agent Chat: the ones that need the person, that they're waiting on, in threads they follow, or everyone's. A follow-up is a request, a question or an FYI, usually to one person, opened by a message |
| `read_follow_up` | One follow-up: where it stands, who it waits on, what was answered, and the message that asked it |
| `update_follow_ups` | Change where follow-ups stand: acked, on it, done, cancelled or reopened, or no longer urgent. Other people see the change, and it can notify them |
| `list_decisions` | The decisions recorded in Agent Chat, the latest first |
