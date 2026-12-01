# VisualScan: Plan

A Claude Code side pane for coding streams that shows viewers, live, what the AI agent is doing: the model, the tokens it consumes, its current action, the project's state, and an ASCII animation.

- Repo: https://github.com/natnaelmichael/VisualScan (public, GPL-3.0-only)
- Install (others): `/plugin install visualscan --marketplace natnaelmichael/VisualScan`
- Last updated: 2026-11-30 (1.0.0, prepared for the plugin directory)

---

## 1. Completed features

### 1.1 Pane and widgets
- The pane opens on `session.start`, and `/visualscan` reopens it.
- Every element is a bordered **widget**, defined in `hooks/widgets.tsx` as `{ id, title, size, enabled, lines?, maxRows?, body }`.
- Sizes are `half` (two side by side), `full`, and `fill` (full width, taking the rows left over).
- The layout is set by the order of the `WIDGETS` list: Model + Tokens, then Current action + Project, then Animation.

### 1.2 Model widget (half)
- Shows:
  - name and id
  - effort
  - max output
  - price per million input and output tokens
  - a context bar with used/total and %
  - session cost
  - requests and output totals
- Specs come from `hooks/models.ts`, a hand-kept table:
  - Fable 5.2/5.1/5
  - Opus 5.5/5/4.8/4.7/4.6
  - Sonnet 5.5/5/4.6
  - Haiku 5.5/4.5
- The table is matched by id substring.
- After a reload, the model is restored from the last snapshot and from `$.session.model()`, so the widget is filled before the first request.

### 1.3 Tokens consumed / sec widget (half)
- A 4-row live bar graph that is always drawn, with a baseline when idle.
- Under it are `now X/s · peak Y/s` and the output tokens/sec.
- Input consumed per request = `input + cache_read + cache_creation`.
- That total is spread from the request's send time to its first chunk, in 1 s buckets.
- At the first chunk, the last known context size stands in as a live estimate. It is corrected to the exact usage at the stop chunk.

### 1.4 Current action widget (half)
- Shows the engine's raw names only:
  - `turn.step` (request sent, no chunk yet)
  - `thinking`
  - `text`
  - the tool's raw name (`Bash`, `Edit`, `mcp__…`)
  - `session.compact`
- `Finished` is the only hand-written label.
- Priority order: compaction > running tool > streaming chunk > `turn.step` > Finished.
- Each label carries a hidden *kind*, used later for per-action colour through `theme.action`.

### 1.5 Project widget (half)
- **`Tests passed: x/y (n ms)`:**
  - GitHub CI comes first, from the check runs of `HEAD` (via `gh api`). It refreshes every 30 s, every 10 s while checks are running, and after a git push, commit or checkout.
  - If there are no checks, it falls back to the last test command the agent ran in Bash, parsed from its output. Supported runners: bun / `claude plugin test`, jest, vitest, pytest, cargo, mocha, `go test -v`.
- **`Languages: A(xx.xx%), …`:**
  - The top 3 by lines of code over tracked files.
  - Only programming and markup languages count; docs and data are left out.
  - Refreshes every 30 s and after file edits.

### 1.6 Animation widget (fill)
- Plays one of 15 bundled pieces from https://www.ascii-magic.com/ascii, or any other piece when downloads are allowed.
- **Choosing the piece:** `ANIMATION_URL`, looked up in this order:
  1. the process environment
  2. the project's `.env`
  3. the mod's `.env`
  4. the default, `https://www.ascii-magic.com/ascii/cpu-cores`
  `.env` is re-read every 5 s, so pieces switch live. Only `ascii-magic.com/ascii/<slug>` URLs are accepted.
- **Files:**
  - 15 pieces and `lib/kit.js` are bundled in `ascii/` (MIT, unchanged from npm `ascii-magic-art@1.1.0`; listed in `ascii/README.md`).
  - Other pieces are downloaded only when `VISUALSCAN_ALLOW_DOWNLOADS=1` is set (env, then the project's `.env`, then the mod's `.env`): once with `curl`, along with their relative imports, into `<CLAUDE_PLUGIN_DATA>/ascii/`. Without it, the widget says the piece isn't bundled. Turning the flag on or off is picked up at the next 5 s check.
- **Running:** `hooks/ascii-runner.mjs` runs under `node --permission`, with read access only to the piece's folder. It prints one JSON frame per line, capped at 15 fps.
- **Drawing:** a `Raster`, painted per frame with `$.ui.blit`, so the rest of the pane isn't re-rendered.
  - The widget's height matches the piece's own cols:rows ratio at full width. If there's no room for that, it fits the height and centres the piece.
  - Picture rows are sampled to the nearest cell.
  - Rows with letters or digits are laid out word by word, so labels never get misspelled.
  - The first and last rows are always kept.
- **Tested pieces:** all 15 bundled pieces run under the sandboxed runner; cpu-cores (80×22), world-map-pings (100×32) and campfire (80×34, 47-colour palette) were checked in the pane.

### 1.7 Theme
- All colours come from `hooks/theme.ts`:
  - `BACKGROUND` `#000000` (black; previously navy `#000080`)
  - `TEXT_PRIMARY` goldenrod `#DAA520`, for text, titles and round borders
  - `TEXT_SECONDARY` white `#FFFFFF`, for secondary text, the empty part of the context bar and the graph baseline
- The pane background is set through `$.ui.open({ backgroundColor })`.

### 1.8 State file
- `<CLAUDE_PLUGIN_DATA>/state.json` (the plugin's own data folder, from `$.process.hookEnv()`) holds the whole snapshot: model, context, cost, tokens, action, project, animation.
- It's written every 1 s tick, plus on changes (throttled to 250 ms).
- It's meant for a future herdr panel or OBS overlay.

### 1.9 Repo and distribution
- `.claude-plugin/marketplace.json` makes the repo its own marketplace.
- README, GPLv3 `LICENSE`, `.env.example`. `.env` is gitignored.
- Tests are in `hooks/visualscan.test.tsx` (14 passing); `claude plugin validate` passes, and `tsc` is clean.

---

## 2. Development notes

### 2.1 Local setup (the repo is the primary copy)
- `~/.claude/settings.json` sets `"env": { "CLAUDE_CODE_PLUGIN_DIRS": "/Users/natnael/Youtube Projects/VisualScan" }`, so every session loads the mod from this folder and hot-reloads it when a turn ends.
- This session's mod folder, `~/.claude/dev-mods/<session>/visualscan`, is a symlink to the repo.
- Don't also `/plugin install` VisualScan from GitHub on this machine: that loads a second copy that only updates on push.

### 2.2 Commands
```
npx -y -p typescript@5.6.3 tsc -p .   # type-check (tsconfig extends .claude-plugin/types/)
claude plugin test .                  # unit tests
claude plugin validate .              # manifest + module checks
```

### 2.3 Layout of the code
| File | What it holds |
|---|---|
| `hooks/register.tsx` | The hooks, module state, snapshot `build()`, `publish()` (state atom + state.json), 1 s tick, CI and language refresh |
| `hooks/core.ts` | `Tracker` (action priority), raw labels, `Rate` (token buckets), graph rows, bar, number formatting |
| `hooks/models.ts` | Model specs table |
| `hooks/project.ts` | Test-output parsing, CI check-run summary, language shares |
| `hooks/widgets.tsx` | Widget list, layout (`layoutWidgets`), rendering |
| `hooks/animation.ts` | Pure helpers: `.env` parsing, slug and import checks, frame → Raster cells |
| `hooks/player.ts` | Animation player: URL resolution, download, sandboxed runner, blit |
| `hooks/ascii-runner.mjs` | Node script that plays one piece and prints JSON frames |
| `hooks/theme.ts` | Colours and borders |
| `types/index.d.ts` | `$.state` contract (`Snapshot`, shape tag `snapshot-3`) |

### 2.4 Engine facts learned
- **Hooks:** `turn.step` is an async generator. Its chunks have kinds `thinking`, `text`, `tool` and `stop`, and the stop chunk carries `usage`. The API reports input tokens once per request, so the per-second input rate is calculated, not measured.
- **Raster:** `cells` is base64 of little-endian u32 triplets `[codePoint, fg, bg]`, where `0x01000000` means the terminal default. Characters must be printable, one cell wide, and in the BMP; anything else is drawn as `*`.
- **Reloads:** a reload re-runs `register` and `session.start`. `$.state` survives a reload; module variables start over. Change the shape tag in `types/index.d.ts` whenever the snapshot changes.
- **ascii-magic pieces:**
  - Each piece is an ES module exporting `meta` {slug, name, cols, rows, fps, palette, params?} and a default `create(values?)` that returns `t => string | {text, color}`.
  - Imports: 731 of the 734 pieces use `lib/kit.js`, 92 use `lib/scene.js`, 3 use `lib/image.js`.
- **Node's permission model** checks real paths, so links must be resolved first (done with `realpath`).

### 2.5 Working with Claude Code on this repo
- Edits to this folder are edits to a live, loaded mod. The auto-mode classifier sometimes declines to judge them. When that happens, changes are staged in the session scratchpad, and the user copies them in with `rsync` or `cp`.

---

## 3. Security risks

| # | Risk | Current mitigation | To do |
|---|---|---|---|
| S1 | **Downloaded pieces are third-party code that runs on the machine.** If ascii-magic.com were compromised, any piece could be malicious. | Pieces run under `node --permission`, reading only the piece folder: no network, file writes, child processes, workers or addons. Imports must stay inside the library root. Only `ascii-magic.com/ascii/<slug>` URLs are accepted. | Node documents its permission model as a safety net, not a full sandbox. Add OS-level sandboxing (`sandbox-exec` on macOS, or a container), and limit memory (`--max-old-space-size`) and CPU time. |
| S2 | **No integrity check on downloads.** Files are trusted as served, and the cache is trusted forever. | HTTPS only (`--proto =https`); 20 s timeout. | Record a SHA-256 per file, or pin to the npm `ascii-magic-art` package with its registry integrity hash, and verify before running. |
| S3 | **Cache poisoning.** Anything that can write to `<CLAUDE_PLUGIN_DATA>/ascii/` can change code that runs on the next start. | That folder is only readable by the runner. | Verify the hashes from S2 at every start, not only at download. |
| S4 | **A project's `.env` can choose the piece.** A cloned repo can pick which piece plays. | Limited to ascii-magic.com slugs. | Optionally only read the mod's own `.env`, or ask before playing a piece named by a project. |
| S5 | **Running `git` and `gh` inside whatever repo the session is in** (Project widget). Repo-local git config, such as `core.fsmonitor`, can run commands. | Read-only commands only (`ls-files`, `rev-parse`, `remote get-url`, `gh api`), run with `-c core.fsmonitor=false -c core.hooksPath=/dev/null`; no shell pipelines. | Run git with a clean environment too. |
| S6 | **Information on stream.** The pane shows cost, model, repo languages and test results; `state.json` holds the same data. | `state.json` is mode 600; the pane shows no prompts, file contents or secrets. | Keep it that way: never put prompt text, tool inputs or paths in the snapshot. |
| S7 | **Resource use by pieces** (an endless loop or a memory blow-up). | Frames capped at 15 fps. | Limit memory and CPU (see S1), and add a watchdog that restarts or stops a runner that goes silent or floods output. |

---

## 4. Bugs to patch

| # | Bug | Detail | Fix idea |
|---|---|---|---|
| B1 | ~~Orphaned runner processes~~ **Fixed 2026-11-25** | Three `ascii-runner.mjs` processes were found running for 4–8 days: hot reloads left the previous module's player running. | Each player reports its pid; the mod records it in `<CLAUDE_PLUGIN_DATA>/runner-<session>.pid` and kills it (after checking it is an `ascii-runner.mjs`) on every load and before each new piece. The runner exits by itself when its parent process changes. A piece that stops is restarted at the next 5 s check (up to 5 times in a row without a frame), but only by the module that owns the pidfile. |
| B2 | Art made of letters is mis-laid out | Rows containing letters or digits are treated as text and laid out word by word. Pieces whose picture *is* letters (matrix rain, glyph art) would be squeezed wrongly. | Treat a row as text only if it looks like words (short runs separated by spaces, mostly alphanumeric), or let a per-piece setting decide. |
| B3 | Downloaded pieces never refresh | Site updates are never fetched. | Add a cache version or ETag check, or a `/visualscan refresh` command. |
| B4 | Layout jump on piece start | Until `meta` arrives, the widget takes every spare row, then shrinks to the piece's ratio. | Cache each slug's `cols`/`rows`, or keep the previous height until the meta arrives. |
| B5 | Empty space below the animation on tall panes | At full width the ratio sets the height, so spare rows go unused. | Let the empty space go to the other widgets (e.g. taller graph), or offer a "fill height" mode that crops. |
| B6 | Pieces with `lib/image.js` (photo pieces) are untested | They may need to load image assets, which the sandbox or the import scan may block. | Test the 3 pieces; download their assets with the import set. |
| B7 | Wide or emoji characters drawn as `*` | Needed by the Raster's one-cell rule. | Map common wide glyphs to one-cell look-alikes. |
| B8 | Old Node versions fail | `--permission` needs a recent Node (tested on v26.7.0); older ones exit with an error. | Check `node --version` first and show a clear message in the widget. |
| B9 | `state.json` written in place | A reader could see a half-written file. | Write to a temp file and rename it. |
| B10 | The Tests line never uses CI for this repo | The repo has no GitHub Actions, so it always falls back to local results. | Add a workflow (see 5.1). |
| B11 | The input rate is an estimate | The API gives one total per request, so the curve is spread, not measured. | Document it on screen (hover or footnote); nothing to fix in the API. |
| B12 | The model table needs manual updates | New models show without specs until added. | Fetch specs from the Models API if it becomes available to mods, or warn on an unknown id. |

---

## 5. Future upgrades

### 5.1 Near term
- **CI:** a GitHub Actions workflow running `tsc` and `claude plugin test`, so the Tests line shows real CI results.
- **Per-action colours** via `theme.action` (e.g. thinking, text, tool kinds).
- **Widget toggling and placement:** a `/visualscan widgets` command, with settings saved through `$.store` (enabled, order, size).
- **Theme presets** (navy, black, royalblue…) chosen in `.env` or by command.
- **Animation:** a `/visualscan animation <url>` command; piece parameters from `.env` (pieces' `meta.params`); an option to pause the animation while the agent is busy, or to react to its state.

### 5.2 Later
- **Herdr panel** reading `state.json` (herdr mods can read files on a timer).
- **OBS browser overlay** reading `state.json`.
- **Subagent detail:** which helper is running, and its own current action.
- **Action-change effects** for stream flair.
- **Directory listing:** icon added and the 1.0.0 release prepared (bundled pieces, opt-in downloads, plugin data folder, README disclosure); submitted through https://claude.ai/directory/manage. Screenshots still to add.
- **Other agents:** an OpenCode plugin that writes the same `state.json`.

---

## 6. Feedback history (decisions made)
1. **Labels:** raw engine names for actions; only `Finished` is hand-written. There's no `Tool:` prefix.
2. **Widgets:** every element is a widget, half width by default, with toggling and placement to come. The Tokens graph is always shown, with the now/peak text.
3. **Theme:**
   - The first colours were cornflowerblue → royalblue → navy backgrounds with goldenrod text and borders; grey became white.
   - The colour constants were then renamed to `BACKGROUND` / `TEXT_PRIMARY` / `TEXT_SECONDARY`, and the background is now black.
4. **State file:** JSON written every tick, for herdr or OBS.
5. **Project widget:** prefers GitHub CI over local test results. Languages are the top 3 by lines of code, shown with 2 decimals.
6. **Animation widget:**
   - It's chosen by `.env` `ANIMATION_URL`, with `cpu-cores` as the default.
   - 15 pieces are bundled; other pieces are downloaded only when `VISUALSCAN_ALLOW_DOWNLOADS=1` is set (needed for the plugin directory's policy on external resources).
   - It fills the full width at the piece's own ratio, and labels stay unbroken.
