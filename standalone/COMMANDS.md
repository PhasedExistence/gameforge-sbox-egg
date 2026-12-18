# s&box server egg: commands, files and tools

Everything here works with both eggs (Linux native and Windows build under Wine). It all runs through the s&box
engine's own control channel (`-mcp`), which the egg turns on for every server.

## Panel console commands

Type these in your panel's console. Anything **without** `!` still goes straight to the s&box server console
(`status`, `kick <name>`, convars...), exactly as before.

| Command | What it does |
|---|---|
| `!help` | Lists every command. `!help profile` explains one. |
| `!status` | Game, scene, s&box version, when it started, players, memory, what the server spends its time on, error and warning counts. |
| `!perf` | Performance right now: frame rate and slow frames (from the lag watch), main thread time per category (Physics, Update, Network, UI...), memory, garbage collection. |
| `!net` / `!net 10` | Connections with ping, quality and bandwidth. With seconds: which RPCs and synced values cost the most bandwidth over that time. |
| `!profile` / `!profile 15` | Records a profiler capture (1-30 s, default 5) and lists the slowest code with source files. Saved as a `.sprof` file you can download from the Files tab. |
| `!lag` | Lag report: frame times, recent stalls, and the last automatic profiler capture. |
| `!errors` | Errors since the server started, grouped by kind, with counts. `!errors all` adds warnings, `!errors warnings` shows only warnings, `!errors clear` resets the counts. |
| `!players` | Who is on right now, with Steam IDs. |
| `!cs <code>` | Runs C# in the live game. `!cs Game.ActiveScene.Name` or `!cs return Connection.All.Count();`. Can be turned off with **Console C#**. |
| `!scripts` / `!scripts run` | Lists the startup scripts, or runs them again now (`!scripts run 02-motd.cs` for one). |
| `!mcp tools` / `!mcp call <tool> {json}` | The engine's tools directly: list every toolset, or call any tool, e.g. `!mcp call perf_memory {"limit":5}`. |

### Reading the numbers

- **Frame time.** A healthy server frame takes about 17 ms (60 per second). An empty server is capped at about 33 ms by
  the idle saver; that's on purpose and not lag.
- **Stall.** One frame that took longer than **Lag threshold** (250 ms by default). Players feel it as a freeze or rubber-banding.
- **p50 / p99 / worst.** Half of the frames were faster than p50, 99% were faster than p99, and worst is the slowest one.
- **Main thread "Async".** Time spent waiting for the next frame. It is not work: a big Async number means the server has spare time.
- **Profiler "self" time.** Time spent in that code itself, not in what it called. The `[file:line]` tells a developer where to look.
  `Sandbox.TaskSource.Yield.Continuation` at the top of an empty server is the idle saver sleeping.
- **GC pause.** Time the game stood still to clean up memory. Regular pauses over ~5 ms usually mean code that allocates every frame.

### Kinds of errors (`!errors`)

| Kind | Usually means |
|---|---|
| exception | Game or addon code crashed while running; the stack trace in `errors.log` names the component. |
| code | Code failed to compile (a broken addon or local project). |
| missing component | A scene or prefab uses a component whose code isn't loaded (a missing or outdated library/addon). |
| missing asset | A model, material or sound the game asked for isn't there. Mostly harmless (something shows a placeholder). |
| network | Connection problems, timeouts, snapshot or relay trouble. |
| physics | Physics warnings (bad colliders, objects out of bounds). |
| other | Everything else the game logged as a warning or error. |

## Files (Files tab)

| File | Contents |
|---|---|
| `.supervisor/errors.log` | Every new kind of warning or error with its full text and stack trace, plus an hourly "most frequent" summary. |
| `.supervisor/lag.log` | Every stall (time, length, players, scene) and every automatic or `!profile` capture with the slowest code. |
| `.supervisor/players.log` | Joins and leaves with Steam IDs. |
| `.supervisor/mcp-access.log` | Every AI-agent (remote MCP) request and every refused one. |
| `.supervisor/server.log` | The server's full console output. |
| `scripts/*.cs` | Your startup scripts (below). |
| `sbox/profiles/*.sprof` | Profiler captures from `!profile`, the lag watch and AI agents. Download and open them in the s&box editor's profiler. |

## Startup C# scripts

Put `.cs` files in the `scripts` folder of your server (made on first start, with `_example.cs`). After **every** game
load they run in name order: `01-settings.cs`, then `02-motd.cs`, and so on. Each file is a C# method body that runs
in the live game, the same as `!cs`. What it returns is shown in the console. Files starting with `_` are skipped.

```csharp
// scripts/01-welcome.cs
Sandbox.Platform.Chat.Say("Server restarted. Have fun!");
return "players: " + Connection.All.Count(c => !c.IsHost);
```

## Error watch, lag watch and Discord alerts

- **Error watch** (on by default) collects everything the game logs as a warning or error: see `!errors` and `errors.log`.
- **Lag watch** (on by default) times every server frame inside the game; a dedicated server has no frame-rate stats
  of its own. When stalls repeat (3 in a minute, or slow frames for 30 s with players on) it records a 5 s profiler
  capture by itself, at most every 15 minutes, so you can see *which code* caused it even if you weren't watching.
- **Discord alerts**: set the egg's Discord webhook and new errors and lag reports are posted there, batched, at most
  every 10 minutes.

## Remote MCP: connect an AI agent to your server

Lets an AI agent such as Claude Code watch and manage your server: read the console, check performance, record and
compare profiler captures, and (if you allow it) run commands or C#.

1. Add an **extra allocation** (port) to your server in the panel.
2. Set **MCP port** to that port and **MCP token** to a long random secret (24+ characters, use a password generator).
3. Pick **MCP access**:
   - `read` (default): status, console output, every performance and profiler tool. It can't change anything.
   - `console`: read, plus console commands. It can kick players, change settings or stop the server.
   - `full`: everything, including running C# in the live game.
4. Restart. The console prints the URL: `http://<server ip>:<mcp port>/mcp`.

Connect from Claude Code:

```bash
claude mcp add --transport http my-sbox-server http://<server ip>:<mcp port>/mcp --header "Authorization: Bearer <MCP token>"
```

Other MCP clients: use the same URL and send `Authorization: Bearer <MCP token>` (or `X-Api-Key: <MCP token>`).
Then ask things like *"why is my server lagging?"*, *"what errors happened in the last hour?"* or *"profile the server for
10 seconds and tell me what's slowest"*.

**Keep the token secret.** Anyone who has it gets the access level you picked, for your server only. Change the token in
the panel to cut everyone off. Every request and every wrong token is logged in `.supervisor/mcp-access.log`; wrong
tokens are answered slowly, and an address is blocked for 30 minutes after 10 failures where the server can see the real
address (behind most panels' port forwarding it can't, so the long token is what protects you). The connection is plain
HTTP, so pick `read` unless you need more, and don't reuse a password from elsewhere.

## Egg settings for these features

| Setting | Default | |
|---|---|---|
| Startup C# scripts | true | Run `scripts/*.cs` after every game load. |
| Console C# | true | Allow `!cs` (and `!mcp call run_csharp`) from the panel console. |
| Error watch | true | Collect warnings and errors (`!errors`, `errors.log`). |
| Lag watch | true | Time every frame, record stalls, profile repeated lag. |
| Lag threshold (ms) | 250 | How long one frame must take to count as a stall. |
| Discord alerts | true | Post new errors and lag reports to the Discord webhook (if set). |
| MCP port | empty | Port of an extra allocation for AI agents; empty = off. |
| MCP token | empty | Secret for AI agents (24+ characters). |
| MCP access | read | `read`, `console` or `full`. |
