# VisualScan

A visual agentic-coding plugin that shows the exact state of your AI agent.

VisualScan is a Claude Code mod: a side pane that opens next to the chat and shows, live, what the model is doing. It's built for coding streams, to give viewers something to watch while the agent works.

## Widgets

- **Model:** the model's name and id, effort level, max output, price per million tokens, context-window fill, session cost and request totals.
- **Tokens consumed / sec:** a live bar graph of the input tokens the model reads per second (input + cache reads + cache writes), with the current and peak rate and the output rate.
- **Current action:** the engine's raw name for what is happening right now: `turn.step` (request sent, waiting for the first token), `thinking`, `text`, a tool's name (`Bash`, `Read`, `Edit`, `WebSearch`, `Agent`, `mcp__…`), `session.compact`, or `Finished` when the turn ends.
- **Project:** `Tests passed: x/y (n ms)` from the GitHub checks of the current commit, or from the last test command the agent ran, and the top 3 languages by lines of code.
- **Animation:** an animated ASCII piece from [ASCII Magic](https://www.ascii-magic.com/ascii), full width, filling the rest of the pane.

The first four widgets are half the pane's width. Text and borders are goldenrod on a black background. Colours live in `hooks/theme.ts`.

## Install

From the Claude plugin directory, or from this repo's marketplace at the prompt of a Claude Code session in a terminal:

```
/plugin install visualscan --marketplace natnaelmichael/VisualScan
```

The pane opens on its own when the terminal is wide enough; otherwise run `/visualscan`.

Requirements: Node.js 22.13 or later for the Animation widget (it uses Node's permission model). `git` and the GitHub CLI (`gh`, signed in) are optional, for the Project widget.

## Choosing the animation

Set `ANIMATION_URL` in your project's `.env` (see `.env.example`) to one of the bundled pieces:

```
ANIMATION_URL=https://www.ascii-magic.com/ascii/world-map-pings
```

Bundled pieces: `cpu-cores` (the default), `world-map-pings`, `campfire`, `network-traffic`, `line-chart-live`, `code-editor`, `git-log-graph`, `boot-sequence`, `plasma`, `synthwave-grid`, `fireworks`, `rotating-cube`, `spinning-torus`, `earth-rotating`, `black-hole`.

An environment variable of the same name wins over the `.env`, and edits to `.env` are picked up within about 5 seconds.

### Other pieces (opt-in download)

ASCII Magic has over 700 pieces. VisualScan downloads nothing unless you turn it on:

```
VISUALSCAN_ALLOW_DOWNLOADS=1
```

With that set (in `.env` or the environment), a piece that isn't bundled is downloaded once over HTTPS from `https://www.ascii-magic.com/ascii/`, with the modules it imports, into the plugin's data folder. Only `ascii-magic.com/ascii/<piece>` URLs are accepted, and imports must stay inside the piece library. Without it, an unbundled piece shows a message in the widget instead.

## What VisualScan runs, reads and writes

VisualScan sends no data anywhere. Everything it does is listed here.

**Commands it runs**, in the session's working folder:

| Command | What for |
|---|---|
| `git remote get-url origin`, `git rev-parse HEAD`, `git ls-files -z` | Find the GitHub repo, the current commit and the tracked files. Run with `core.fsmonitor` and hooks turned off. |
| `gh api repos/<owner>/<repo>/commits/<sha>/check-runs` | Read-only: the commit's CI results, using your own `gh` sign-in. Every 30 s, every 10 s while checks are running. |
| `find`, `wc -l` | Count lines of code per language. Every 30 s and after file edits. |
| `node --permission … hooks/ascii-runner.mjs` | Play the animation. The piece can read only its own folder: no network, no file writes, no child processes. |
| `realpath`, `ps`, `kill` | Resolve the piece folder's real path, and stop the animation process VisualScan itself started (checked by its command line) when the mod reloads. |
| `curl` | Only with `VISUALSCAN_ALLOW_DOWNLOADS=1`: download a piece from ascii-magic.com. |

**What it reads:** the output of the agent's test commands (to show the pass count), `ANIMATION_URL` and `VISUALSCAN_ALLOW_DOWNLOADS` from the environment, the project's `.env` and the plugin's `.env`, and the session's model, usage and cost from Claude Code.

**What it writes**, all inside the plugin's data folder (`CLAUDE_PLUGIN_DATA`):
- `state.json`: the pane's current data (model, context, cost, token rates, current action, project, animation), rewritten every second, so other displays such as an OBS overlay can show the same data. It holds no prompts, file contents, tool inputs or paths.
- `runner-<session>.pid`: the animation process's id, so a reload can stop it.
- `ascii/`: downloaded pieces, only when downloads are turned on.

## Notes

- The input rate is calculated: the API reports each request's input total once, so it's spread over the time before the first token and smoothed over a few seconds.
- See `plan.md` for the design and roadmap.

## License

VisualScan is free software, licensed under the [GNU General Public License v3.0](LICENSE).

The bundled ASCII Magic files in `ascii/` are MIT-licensed by ASCII Magic; see `ascii/README.md`.
