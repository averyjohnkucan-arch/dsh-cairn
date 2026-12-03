# Cairn boards for DeepSeek Harness

Keep a project board in your DSH chat. A **fact** records an observation, an **intent** links one or more facts to a proposed step, and a **hint** preserves advice for later. When you learn the result of a step, attach the new fact to its intent. You can also record which facts establish the goal.

## Install from GitHub

Open **Plugins → Add plugin** in DeepSeek Harness and paste the repository URL.

```text
https://github.com/averyjohnkucan-arch/dsh-cairn
```

For the DSH web profile, the equivalent CLI command is

```sh
dsh plugin --profile web add https://github.com/averyjohnkucan-arch/dsh-cairn
```

After a CLI install, start or restart `dsh web`. Open a new chat in that profile. The bundle appears as **Cairn boards** and uses your existing model configuration. It ships ready-to-load JavaScript. The standard DSH web profile supplies the Cordis `tools` and `storageDomain` services.

## Try it

> Create a Cairn board called `booklet` titled “Print a field guide.” I have a draft PDF. My goal is a legible printed booklet.

> Add a hint to use recycled paper. Propose printing one sample from the starting fact.

> I printed it. The map labels were legible. Record that as the fact concluding the sample-print intent, then show me the board.

DeepSeek uses two tools.

| Tool | What you can ask for |
| --- | --- |
| `cairn_board` | List boards, create or show a named board, import Cairn YAML into a new board, or export a snapshot. |
| `cairn_entry` | Add a fact or hint, propose an intent from fact IDs, conclude that intent with an observed fact, or link evidence to the goal. |

The starting and goal facts are named `origin` and `goal`. Showing the board returns fact and intent IDs. Each page includes up to 12 entries of each kind. Importing uses a new board name so the existing board stays available.

## Storage and interchange

Boards persist in the host’s configured Harness storage backend. Chats with the same working directory see the same boards on that host. A chat with no working directory gets its own boards. To move one, ask for a YAML export and paste the YAML into a chat in the destination workspace.

The importer accepts the project, facts, hints, and intents from Cairn’s YAML export, up to 1 MiB per import. It preserves multiple source facts, pending and concluded intents, and their author and timestamp fields. Cairn omits intent IDs from its YAML, so the plugin assigns display IDs in export order. Newly recorded timestamps use UTC. Board content retrieved in chat enters the context of that chat’s configured model.

Proposed steps stay on the board for a person to carry out. Worker names and bootstrap settings in imported snapshots are historical data.

## Fresh-machine restore

1. **Before the wipe**, list the boards in each workspace you use. Export each board as Cairn YAML and keep the files and their board names in your backup. This also works for a board scoped to a chat without a working directory.
2. **On the new machine**, install Node.js 24.9 or later, make pnpm available, and restore your usual Harness model or provider. Cairn has no model weights to download and needs no separate API key.
3. **Install the plugin** using the GitHub URL above. To reproduce the tested versions, run the following commands.

   ```sh
   npx --yes @deepseek-ai/dsh@0.2.2-rc.5 plugin --profile web add 'https://github.com/averyjohnkucan-arch/dsh-cairn#v0.1.0'
   npx --yes @deepseek-ai/dsh@0.2.2-rc.5 web
   ```

4. **Restore and check a board.** Open a chat in its destination workspace. Ask to import the saved YAML under an unused board name, then show the board. Check the fact IDs and the source and destination of a concluded intent.

For a direct copy with the standard JSON backend, stop DSH and back up the entire `$DSH_HOME/storages/cairn_boards/` directory. The default location is `~/.dsh/storages/cairn_boards/`. Copy that directory into a fresh DSH home before starting the new host, then reopen the **same absolute workspace path**. The storage key includes the resolved path, or the session ID for chats without a working directory. YAML import works when either identity changes.

### Compatibility check

On December 3, 2026, v0.1.0 passed fresh installs through both Plugin Manager and the CLI on DSH 0.2.2-rc.5 (npm's `latest` at the time), Node.js 24.22.3, and pnpm 11.25.0. Both tools ran through the native executor. The checks covered concurrent edits, board visibility across chats, workspace isolation, host restart, a cold copy of the JSON store, and a YAML restore into a renamed workspace. Earlier checks passed on DSH 0.2.2-rc.4.

For a future Harness upgrade, run the tests below, install into an empty web profile, and repeat the **Try it** example. Restart that host and show the same board. The automated host checks exercise the tool calls directly. A prompt through your configured model verifies that provider separately.

## Development

Use Node.js 24.9 or later.

```sh
npm ci
npm test
```

This independent Cordis implementation adapts Cairn’s board model and YAML format. It is distributed under the GNU Affero General Public License v3. [Upstream Cairn](https://github.com/oritera/Cairn) · [Upstream YAML exporter](https://github.com/oritera/Cairn/blob/8e7e0ea67552383851dfcabfba0c4e9c8d007878/cairn/src/cairn/server/routers/export.py) · [License](LICENSE)
