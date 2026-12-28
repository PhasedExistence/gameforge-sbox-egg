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
| `!lag` | Lag report: frame times, recent stalls, how long joins took, and the last automatic profiler capture. |
| `!errors` | Errors since the server started, grouped by kind, with counts. `!errors all` adds warnings, `!errors warnings` shows only warnings, `!errors clear` resets the counts. |
| `!players` | Who is on right now, with Steam IDs. `!players history`: how many different players came in the last day, week and month, how many were new, the most at once, how long they stay. |
| `!ban [here] <player> [time] [reason]` | Bans and kicks. The player is a name (quotes if it has spaces) or a SteamID64, also someone who left. Time: `30m`, `12h`, `7d`, `2w` or `forever` (the default). Example: `!ban "Bad Guy" 7d prop spam`. |
| `!unban [here] <SteamID64 or name>` | Lifts a ban. |
| `!bans [words]` | Who is banned, until when, why and by whom. Words search the list. |
| `!kick <player> [reason]` | Kicks a player who is on. |
| `!mute <player> [time] [reason]` | No text chat for a player: 30 minutes unless you say otherwise. `!unmute <player>`, `!mutes` lists them. See [Moderation](#moderation). |
| `!warn <player> <reason>` | A warning only the player sees. The third within 30 days is a ban for a day (**Warnings before a ban**). |
| `!who <player>` | What this server knows about a player: visits, time played, names used, warnings, mutes, bans, kicks, reports. |
| `!rename <player> [new name]` | Calls a player something else on this server, also next time; without a new name the Steam name counts again. See [Player names](#player-names). |
| `!names [test <name>]` | The rules for names and who is called something else; `test` says what would happen to a name, `allow <player>` lets one player use any name. |
| `!joinsize` | What a joining player has to load of the running game, and which objects take the most of it. |
| `!crashes` / `!crashes 10` | The last crashes: when and why (out of memory, killed, segfault...). Full reports in `.supervisor/crashes/`. |
| `!git` | Deploy from GitHub: what is running, what is waiting, and how updates arrive. See [Deploy from GitHub](#deploy-from-github). |
| `!updates` | s&box, game and Workshop updates: what the server runs, what is newer, restart for it now or at a time. See [Updates](#updates-sbox-game-and-workshop). |
| `!hotload` | Hotload game updates: which version of the game runs from its unpacked copy and the last hotloads. `!hotload check` looks for a new version now. See [Hotload game updates](#hotload-game-updates). |
| `!catalog` | What game, map and Workshop add-ons the catalog picked, and the panel settings underneath. `!catalog search games\|maps\|addons <words>`, `!catalog game <org.name>`, `!catalog map <org.name\|none\|panel>`, `!catalog add <Workshop link or id>`, `!catalog remove <id>`, `!catalog clear`, `!catalog apply [now\|empty]`. |
| `!test` | A test copy of the game beside the live server. `!test start [game] [map] [copy-data] [players N]`, `!test status` (when it is ready and how to join), `!test log [n]`, `!test cmd <console command>`, `!test stop`, `!test clean`. |
| `!disk` | What takes the disk space: the s&box install and caches (downloaded again on their own), logs, the test copy, your own files, and leftover upload archives in the server root. An s&box update needs a few GB free. |
| `!content [n]` | What players tried to load that the server does not have: files from other games (Garry's Mod, Half-Life 2, TF2 and so on), counted per game and per file. |
| `!maps [status\|next\|set <map>]` | The map rotation: which map is on, which is next and when. `next` or `set` changes now, with the usual restart warning. |
| `!guard 12345` | The Steam Guard code, when the console asks for it while signing in to Steam (Wine build). See [Steam Guard](#steam-guard). |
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
| `.supervisor/players.log` | Joins and leaves with Steam IDs; the Steam name in brackets when somebody is shown under another one. |
| `.supervisor/names.json` | Who is called something else (`!rename`) and who may use any name (`!names allow`). |
| `.supervisor/bans-audit.jsonl` | Everything moderation did, with time and who: bans, kicks, mutes, warnings, reports, held-back chat lines, names turned away, idle players. |
| `.supervisor/mutes.json`, `warnings.json` | Who is muted until when, and the warnings of the last 30 days. |
| `.supervisor/mcp-access.log` | Every AI-agent (remote MCP) request and every refused one. |
| `.supervisor/crashes/crash-*.txt` | One report per crash: why (out of memory / killed / segfault...), exit code, running since, players on, memory, the most frequent errors and the last 150 log lines. The last 20 are kept. |
| `.supervisor/git-deploy.log` | Every GitHub update: staged, went live, webhook calls (and refused ones). |
| `.supervisor/updates.log` | Every newer game or Workshop version found, and what was done about it. |
| `.git-deploy/` | The copy of your GitHub repository or releases the server runs. |
| `.pteroignore` | What panel backups skip (below). |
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

## Deploy from GitHub

**Run as package** (`GIT_PACKAGE`, e.g. `republicrp.galactic_roleplay_v2`): a repository's `.sbproj` often says Org
`local`, which would make the server a different game from the published one (other save folder, every asset downloaded
from the server instead of Steam's CDN). With Run as package the server runs the repository's code under the published
name; the repository itself is not changed. **`!git branch <name>`** switches branches right away (with Dev mode on,
code hotloads without a restart; changed assets need one); `!git branch reset` goes back to the panel's Git branch.

Run your game straight from a GitHub repository instead of uploading files. Set **Git repository** (`owner/repo`) and
the server clones it, finds the `.sbproj` and runs it. Private repository: add a **Git token** (a GitHub fine-grained
token with read-only *Contents* access to that one repository).

**Two modes (Git mode):**
- `branch`: runs the source of a branch (**Git branch / release**, default `main`). Many teams keep a separate
  `server` branch that only gets ready, tested builds. With **Dev mode** on, pushed code hotloads without a restart.
- `release`: runs a GitHub Release. Attach a zip of your ready, compiled server build to a release (by hand or from
  GitHub Actions) and the server takes the newest one (`latest`) or one tag. `source` as **Git release file** uses the
  release tag's source code instead. GitHub Releases are free; each file can be up to 2 GB.

**When updates arrive:** at every start; every **Git check (minutes)**; and instantly on push with the webhook below.

**When updates go live (Git apply):**

| Git apply | A new push or release... |
|---|---|
| `restart` (default) | goes live right away: players get the normal restart warnings (Dev mode hotloads code instead). |
| `when-empty` | is downloaded, and the server restarts into it once nobody is on. |
| `next-restart` | is downloaded and goes live at the next restart: a scheduled one, one you start, or after a crash. |
| `scheduled` | is downloaded and goes live at **Git apply time** (e.g. `04:00`) the next time that time comes round. |
| `manual` | is downloaded and waits for you to type `!git apply`. |

So you can push to GitHub whenever you like and choose when players get it.

| Command | What it does |
|---|---|
| `!git` / `!git status` | What is running, what is downloaded and waiting, when it goes live, the last check and any error. |
| `!git check` | Look for a new push/release now (follows Git apply). |
| `!git pull` | Update and go live now, whatever Git apply says. |
| `!git apply` | Put the waiting update live now. `!git apply at 22:00`, `!git apply in 30m` or `in 2h` schedules it; `!git apply cancel` cancels. |
| `!git pause` / `!git resume` | Hold every new push back (still downloaded, never deployed) until you resume, in any mode. Handy before an event. |
| `!git log` | The last 10 commits (branch mode) or releases (release mode). |
| `!git rollback` | Go back to the previous version. It stays **pinned** there (automatic updates pause) until `!git pull`. |

**Deploy on push (webhook):** set **Git webhook secret** (16+ random characters) and a **Web port** (below). In GitHub:
repository *Settings → Webhooks → Add webhook*: Payload URL `http://<server ip>:<web port>/github`, content type
`application/json`, the same secret, and the event *Just the push event* (branch mode) or *Releases* (release mode).
Each push to the followed branch then reaches the server within seconds and goes live by Git apply. Calls without the
right signature are refused and logged.

Every update, failure and rollback is logged in `.supervisor/git-deploy.log` and, with a Discord webhook, posted there.
If GitHub can't be reached at start, the server starts the last good copy.

## Updates (s&box, game and Workshop)

Three kinds of update, each with the same choices:

- **s&box itself** (a new server build on Steam, checked every **Update check (seconds)**): **s&box update apply**,
  default `restart`. Players whose s&box already updated may not be able to join a server on the older build, so
  `restart` is safest for public servers. If a build fails to install (for example a beta branch without a Steam
  account), it's reported once and not retried by itself; `!updates apply` tries again.
- **The game and Workshop items**: a running server keeps what it loaded; newer versions only arrive when the game
  starts again. The egg watches sbox.game and the Steam Workshop (your Game, Map, Workshop items and Workshop
  collection) every **Game update check (minutes)**: **Game update apply**, default `when-empty`.
  Collections and items can be **Public or Unlisted**: both load and both are watched for updates (Unlisted ones
  through their Workshop pages, since Steam's public lookup can't see them). **Private or friends-only** ones are
  skipped by s&box; the console names them at every start.
- **GitHub deploy**: **Git apply** (see [Deploy from GitHub](#deploy-from-github)).

Any restart installs whatever is waiting: a newer s&box build first, then the newest game and Workshop versions.

**Without a Steam account (Linux):** since 18 Dec 2026 Steam no longer gives an anonymous sign-in the file lists of the
build a server already has, so a normal SteamCMD update fails. The egg then lets SteamCMD check every file against the
new build instead: only changed files download, but it takes longer and needs free disk space for about a second copy
of s&box (~10 GB) while it runs. Setting **Steam account** / **Steam password** (any free account that has claimed
s&box) gives normal, quick updates.

**Downloads go over IPv4.** SteamCMD's IPv6 downloads are often many times slower (measured on our nodes: about 108 MB
against 9 GB in the same 75 seconds), and SteamCMD switches back to IPv6 by itself at every start, so the egg keeps
SteamCMD alone on IPv4. The game server itself is not affected. Set the variable `STEAM_IPV6=true` to let SteamCMD use
IPv6 again.

| s&box / Game update apply | When something newer is out... |
|---|---|
| `restart` | restart now, with the normal player warnings |
| `when-empty` (default) | restart once nobody is on. Players read in chat that an update is waiting. After **Longest wait for an update (hours)**, 6 on new servers, it restarts with players on, after the countdown |
| `next-restart` | only note it: players get it at the next restart |
| `scheduled` | restart at the **Scheduled update time** |
| `manual` | wait for `!updates apply` |
| `off` | don't look |

| Command | What it does |
|---|---|
| `!updates` | The s&box build and game versions the server runs, anything newer, and Workshop items that can't be checked (private or removed on Steam). |
| `!updates check` | Look now. |
| `!updates apply` | Restart for the update now (players get the warnings); also retries an s&box build that failed to install. `!updates apply at 22:00`, `in 30m`, `cancel`. |
| `!updates apply cancel` | No waiting or scheduled restart any more; it also stops a countdown that is running. |
| `!updates pause` / `!updates resume` | Updates are still noticed but never restart the server until you resume. |

**The countdown:** players read in chat when the server restarts and why, at the minutes in **Restart warnings** (5 and 1 by default), at 30 and
at 10 seconds. If the last player leaves meanwhile, it restarts at once. The game is told to quit and gets 30 seconds to save.

Updates are noted in `.supervisor/updates.log` and posted to Discord once each. The engine doesn't reload a published
game in place, so by default a new version means a restart. For a game from sbox.game, **Hotload game updates** below
avoids that when only its code changed. Your own code from GitHub hotloads with GitHub deploy and Dev mode.

## Hotload game updates

**Hotload game updates** = `code` (`GAME_HOTLOAD`), for a game from sbox.game (Game = `org.name`, no Git repository):

- **At every start** the server builds a local copy of the published game in `.workshop-live/<org.name>/` and runs that
  instead of the package, with Dev mode on. The code comes from that version's code archive on sbox.game (the C# source
  every server compiles anyway, about 1 MB); the maps, models and other files come from the game's Workshop item,
  downloaded by SteamCMD and **hardlinked**, so they take no extra disk. The first time it reuses what s&box already
  downloaded. The copy keeps the game's own name, so saves, stats and achievements are those of the published game, and
  joining players install the game from Steam as usual and take only the code from your server.
- **When a new version comes out** (checked every Game update check minutes, or `!hotload check`):
  - only code changed: the changed code files are written into the running copy and hotloaded on the server and on
    everyone connected, within seconds, with **no restart**. Someone still joining is let in first.
  - maps, models, other files or the game's settings changed too: it waits for a restart by **Game update apply**, as
    without this setting (new code could need the new files). The restart builds the new copy.
  - the new code fails to compile: the running version keeps going, and the new one runs as the plain package after the
    next restart.
- Anything that goes wrong at a start (sbox.game or Steam unreachable, a code format the egg doesn't know yet) runs the
  plain package that start, with the reason in the console.
- Needs **Game update apply** other than `off` (that's what looks for new versions).

| Command | What it does |
|---|---|
| `!hotload` | The game and version running from the copy, and the last hotloads (when, which version, files changed). |
| `!hotload check` | Look for a new version now; the result shows in the console within about a minute. |

On CPUs with AVX-512, .NET 11.0.1 miscompiles the C# compiler once it has warmed up: code with float `or` patterns
(`x is 0f or 1f`) then fails to compile with CS8518 "can never match the provided pattern", although it compiled at
start. While the game runs a local project with Dev mode (Hotload game updates, GitHub deploy, an uploaded project), the
egg therefore runs .NET in the game without AVX-512 (`[dev] .NET in the game runs without AVX-512` in the console; the
engine's own code is unaffected). `SBOX_DOTNET_AVX512=on` keeps AVX-512, `off` turns it off for every game.

Hotload costs the game thread 0.3-1 s each time (a full hotload), so it's best for code fixes, not for a game that
publishes every few minutes. A game's own code must cope with being hotloaded (most do; new components added to a
running scene only take effect at the next map or restart).

## Showing in the in-game server list

Steam keeps only the first 127 bytes of a server's "game tags", and the in-game server list only shows servers whose
tags include `hdn:0`. s&box puts that entry near the end, so a game with a long name and scene path (for example
`republicrp.galactic_roleplay_v2` on `scenes/aster_garrison.scene`) gets it cut off and the server silently disappears
from the list. After every game load the egg checks the tags and, only when they are too long, puts the entries the list
filters on first. The console then shows one `[tags]` line saying what was left out. Nothing happens when they fit.

## Test copy (`!test`)

Try a game, a map, an update or your saves without touching the live server: `!test start` runs a second server
process in the same container. It uses the same s&box install (shared through hardlinks, so it adds only a few MB of
disk), but its own saves, settings copy, downloads and logs in `.test/`, its own random password and its own Steam
ID. Players join it from the s&box console with the `connect <id>` line that `!test status` shows (Steam's relay: no
extra port needed). `copy-data` starts it with a copy of the live server's saves; without it, it starts fresh.

It is built to never hurt the live server:
- the live server's console commands, status page, watches and startup scripts only ever talk to the live server;
- it starts only when enough memory is free (**Test copy free memory**, default 3072 MB; a Sandbox test copy uses
  about 2 GB), stops itself above 92% of the server's memory, and the out-of-memory killer always picks it first;
- it runs at low CPU priority, never gets your tokens, passwords or webhooks, stops before an s&box update and after
  **Test copy hours** (default 4), and is left out of backups.

`!test stop` ends it; `!test clean` removes its files (the live install keeps its own). Linux image only for now.

## Catalog: pick games, maps and add-ons

A page on the web port, **`http://<server address>:<web port>/catalog`**, signed in with your **MCP token** (it stays in
that browser tab only). It needs **Web port** and **MCP token** set; **Catalog page** = false turns it off.

- **Games** and **Maps**: everything on sbox.game, searchable, sorted by popular, trending, newest or recently updated.
  *Use this game* / *Use this map* sets it for the server.
- **Workshop add-ons**: paste a Steam Workshop link or ID. The page shows its name and whether it is Public or Unlisted
  (both load; private or friends-only items are skipped by s&box, so they are refused) and adds it to the server.
- **sbox.game add-ons**: to browse. These are loaded by the game itself (for example Sandbox's spawn menu), not by the
  server, so they can't be installed on the server from here.

What you pick goes in `config/catalog.json` and is used **instead of** the panel's Game, Map and Workshop items (the
Workshop items are added to yours) until you clear it. Changes apply at the next restart, or press *Apply: restart now*
(players get the usual warnings) or *Apply when empty*. **Clear catalog picks** (or `!catalog clear`) goes back to the
panel settings exactly, including your own `config/workshop.json`. A game deployed from GitHub always wins over a
catalog game. The console shows `[catalog]` at each start while picks are active.

Searches are cached for 10 minutes and sbox.game and Steam are asked politely (see *Rate limits*), so the page stays
fast and never gets the server's address throttled.

## Rate limits and retries

Everything the egg fetches (sbox.game, Steam, Steam Workshop pages, GitHub) or posts (Discord) goes through one client:
requests to a site are spaced out, a "too many requests" answer pauses that site for as long as it asks (for every part
of the egg at once), short network errors and server errors are retried with growing waits, and other errors are not
retried. Without a **Git token**, GitHub release checks run at most every 5 minutes (GitHub allows 60 requests an hour).
Unlisted Workshop pages are read at most every 15 minutes each; if Steam is busy, the last answer is used.

## Steam Guard

The Windows build signs in to Steam with the server's account. The first time (or when the saved login expires),
Steam may ask for a Steam Guard code. The console then says `STEAM GUARD: type the code ... as !guard 12345` and waits
up to 5 minutes: type the code from the Steam app or the e-mail, as `!guard ABC12`. It's used once, straight away,
and never shown in the console or logs. After one good sign-in the code isn't needed again.

**Never type a code again:** if the account uses the Steam mobile authenticator, put its *shared secret* in
**Steam Guard secret** (`STEAM_GUARD_SECRET`). The server then makes each code itself, exactly like the Steam app does,
and signs in on its own every time. The shared secret is the `shared_secret` value (base64, ends in `=`) in a Steam
Desktop Authenticator `.maFile`, or what ASF stores when it manages the account's 2FA. The official Steam app doesn't
show it. Treat it like the password: it's kept out of logs and away from the game, but anyone who has it can make codes
for that account. A free account used only for servers is the safest choice.

Easier still: upload the account's **`.maFile`** (from Steam Desktop Authenticator, not encrypted, or an ASF export) to the
server folder with the Files tab. The egg finds the file for the account in **Steam user** and uses its shared secret,
no setting to fill in. A full `.maFile` also holds the account's other 2FA keys, so you can trim it to just
`{"account_name": "...", "shared_secret": "..."}`.

## Status page

With a **Web port** set, `http://<server ip>:<web port>/` shows a read-only status page (online/starting/offline, game,
map, players, s&box version, uptime) and `/status` gives the same as JSON for your website or Discord bot (any site may
read it). No player names, IP addresses or settings are shown. Turn it off with **Status page** = false.

## Server type presets

**Server type preset** fills in settings you left at their default (anything you changed yourself wins; the console
lists what it set):

| Preset | Sets |
|---|---|
| `custom` | nothing (default) |
| `public` | GitHub updates restart only when the server is empty. |
| `private` | no status page; warns at start when neither Password nor Allowed players is set. |
| `dev` | Dev mode on, stalls from 100 ms reported, no idle frame cap, GitHub checked every 2 minutes. |
| `event` | nothing changes under the players: no s&box updates, game/Workshop and GitHub updates wait for `!updates apply` / `!git apply`, no idle frame cap. |

## Smaller backups

The egg keeps a `.pteroignore` in the server folder, so panel backups skip the s&box install, SteamCMD, Wine, caches,
logs and the GitHub copy: all of it is downloaded again on start. A backup then holds just your own files (config,
saves, scripts, uploaded projects) and is far smaller and quicker. To manage the file yourself, delete its first line
and the egg leaves it alone.

## Crash reports

When the server process dies, the egg writes `.supervisor/crashes/crash-<time>.txt` with the reason in plain words
(`out of memory: the container's memory limit killed it`, `killed (SIGKILL)`, `segfault`...), puts that reason in the
console and the Discord alert, and restarts the server as before. `!crashes` lists them.

**A game that stands still** (an endless loop in a script or add-on, two parts waiting for each other) doesn't crash: the
server stays in the list, but nobody can play or join. The egg notices when the game hasn't finished a frame for
**Restart a frozen server after (minutes)**, 5 by default, asks it once more, and restarts it when there is no answer. The
report in `.supervisor/crashes/` says whether the game was busy (a loop) or waiting. Long loads don't count: it starts watching
once the game has loaded.

**A game that doesn't load** leaves s&box running with nothing in it. The console then says `THE GAME DID NOT LOAD` with the
reason s&box gave; for a project from GitHub or an upload that is mostly a missing compiled file (names ending in `_c`).

**A quieter console:** Steam and s&box write some lines at every healthy start that look like errors (`[S_API FAIL]`,
`dlopen failed`); the console leaves them out. A line that keeps coming is shown five times and then counted. Everything is
in `.supervisor/server.log` (at most 50 MB, the older part in `server.log.1`). **Hide console lines** = `none` shows it all.

**Launch settings nobody knows:** s&box ignores a setting it doesn't have without a word. After each start the console lists
those from **Extra launch settings** and `server.cfg` (`[settings] ...`), so a typing error doesn't stay hidden.

## Remote MCP: connect an AI agent to your server

Lets an AI agent such as Claude Code watch and manage your server: read the console, check performance, record and
compare profiler captures, and (if you allow it) run commands or C#.

1. Add an **extra allocation** (port) to your server in the panel.
2. Set **Web port** to that port (the same port also serves the status page and the GitHub webhook) and **MCP token**
   to a long random secret (24+ characters, use a password generator).
3. Pick **MCP access**:
   - `read` (default): status, console output, every performance and profiler tool. It can't change anything.
   - `console`: read, plus console commands. It can kick players, change settings or stop the server.
   - `full`: everything, including running C# in the live game.
4. Restart. The console prints the URL: `http://<server ip>:<web port>/mcp`.

Connect from Claude Code:

```bash
claude mcp add --transport http my-sbox-server http://<server ip>:<web port>/mcp --header "Authorization: Bearer <MCP token>"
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
| Server type preset | custom | `custom`, `public`, `private`, `dev` or `event` (above). |
| Git repository | empty | `owner/repo` or an https address; empty = off (the Game setting is used). |
| Git mode | branch | `branch` or `release`. |
| Git branch / release | main / latest | Branch to follow, or `latest` / a release tag. |
| Git project file | empty | Path of the `.sbproj` in the repository; empty = found automatically. |
| Git release file | *.zip | Which release file to use; `source` = the tag's source code. |
| Git token | empty | Private repositories: read-only fine-grained token. |
| Git apply | restart | `restart`, `when-empty`, `next-restart`, `scheduled` or `manual`. |
| Scheduled update time | 04:00 | Time of day for `scheduled` (GitHub and game updates). |
| s&box update apply | restart | Same choices, for new s&box server builds. |
| Game update apply | when-empty | `restart`, `when-empty`, `next-restart`, `scheduled`, `manual` or `off`. |
| Longest wait for an update (hours) | 6 | For `when-empty`: restart after this many hours even with players on, with the usual warnings. 0 = no limit. |
| Game update check (minutes) | 10 | How often to look for newer game and Workshop versions. |
| Hotload game updates | off | `code` = run a game from sbox.game from an unpacked copy and hotload new versions that only change code. |
| Git check (minutes) | 0 | Look for updates every N minutes (0 = at start, by command and by webhook only). |
| Git webhook secret | empty | Turns on deploy on push (16+ characters). |
| Web port | empty | Port of an extra allocation for the status page, AI agents and the GitHub webhook; empty = off. |
| Status page | true | Read-only status page and `/status` JSON on the web port. |
| MCP token | empty | Secret for AI agents (24+ characters). |
| MCP access | read | `read`, `console` or `full`. |

## What the server says in chat

- Everything the server says starts with **SYSTEM:** and has no player name or picture beside it: restart and update warnings, the welcome message, scheduled messages, ban answers, and what you type in the console with `say hello`. Another name: **Server's name in chat**.
- With the chat relay, lines from Discord start with a speech bubble. Somebody called SYSTEM on Discord appears as "Discord user".
- Your own scripts (`scripts/*.cs`, `!cs`) say what you write. `Sandbox.Platform.Chat.Say` works, but players see it as a message from an unknown player.

## Player names

- **Players who pose as the server** (`SYSTEM`, your network name, `[SYSTEM]`, look-alike letters): `warn` (default) tells everyone in chat that this isn't the server, `rename` shows them as `Player 1234`, `kick` doesn't let them in, `off` does nothing. Names with line breaks in them only come from a changed game and are never let in, unless this is `off`.
- **Bad names** looks for slurs and hate, also written as `n4me`, `n.a.m.e` or `naaaame`. `smart` (default): slurs are not let in, with a message that says why, and the third try within a day is a ban for a day on this server; your own words and swearing are renamed. `rename`: all of them are shown as `Player 1234`. `kick`: none of them are let in. `off`. **Swearing in names counts too** adds swear words; **Your own forbidden name words** adds yours.
- Ordinary names that contain such letters stay allowed: the list was checked against 275,000 English words, 135,000 places and 25,000 first and last names. If it is wrong about somebody: `!names allow <player>`.
- **What renaming can do:** the server's own copy of the name changes, so scoreboards, name tags and messages a game fills on the server show the new one, and in s&box's chat the player's lines look like any other player's: a picture, the new name to click on, the text. The picture there is a drawn one, always the same for that player, because every player's computer gets name and picture together from Steam. A game that asks Steam for the name on each player's computer keeps showing the Steam name there. Only `kick` keeps a name off the server completely.
- `!rename <player> <new name>` calls somebody something else, also next time; `!rename <player>` undoes it. Admins with the kick permission can type it in chat. `!names` shows the rules and who is called something else, `!names test <name>` says what would happen to a name.

## Moderation

All of this is for the text chat s&box itself shows; a game with a chat of its own handles that itself. Commands work in the panel console and, for admins with the `kick` permission, in the game chat.

- **Chat filter** (`on` by default): lines with slurs or hate, also in disguise, and spam (the same line three times, more than 8 lines in 15 seconds) are not passed on. Only the writer is told. The third held-back line within 10 minutes mutes them for 10 minutes. Words people talk about, history for example, are fine in chat although they aren't as a name. Swearing counts if **Swearing in names counts too** is on, and so do **Your own forbidden name words**. `slurs`, `spam` or `off` for less.
- **Mutes** (`!mute`) are for text. Voice goes past the server's rules: players can mute a voice for themselves by clicking the name in chat.
- **Warnings** (`!warn`): **Warnings before a ban** is `3 1d` by default, the third within 30 days bans for a day. `off` = only warnings.
- **Reports:** any player can write `!report <name> <what happened>` in chat. Nobody else sees it: it goes to the admins who are on, to the log and to Discord.
- **Kick idle players after (minutes)**: off by default. `20` = always, `20 full` = only while the server is full or has one place left. A warning comes a minute before. Admins stay. Games that don't send the players' input to the server are left alone.
- **Reserved places**: that many places stay free for admins and the SteamID64s you write behind the number.
- **Moderation log on Discord**: a webhook of its own for all of this; empty = the webhook for alerts.

## Bans

- **Where to type it:** the panel console and the game chat. In chat, `!ban`, `!unban`, `!bans` and `!kick` work for admins (**Admins** setting) who have the `ban` / `kick` permission, which is the default. Everyone sees the line they type.
- **What the panel console shows:** every mute, warning, kick, ban or rename an admin makes in the game chat, what the chat filter does and every `!report`, as a line starting with `[mod]`. All of it is kept in `.supervisor/bans-audit.jsonl`.
- **Renamed players** are found by both names, the Steam name and the one everybody sees.
- A ban also counts for accounts that borrow the game from a banned player (Steam Family Sharing).
- **One list for several servers:** set **Shared ban list** (an https address) and **Shared ban list token** on each. A ban on one then counts on all, usually within a minute. `!ban here ...` keeps a ban on this server; `!unban here ...` lets someone in here although the shared list bans them.
- When the shared list can't be reached, the last copy stays in force, and new bans work here at once and are sent later.
- Files, all in `.supervisor/`: `bans.json` (this server's bans), `bans.txt` (plain SteamIDs you keep by hand), `bans-audit.jsonl` (who banned whom, when).

## Saving CPU

- **Idle frame cap:** `30` (default) halves the work of an empty server. `1` makes it hibernate: the game all but stops while nobody is on, the server stays listed and joinable, and the first player wakes it at once. Timers inside the game run slowly while it hibernates.
- **Remove fallen objects**, **Most ragdolls**, **Ragdolls rest after** and **Skeleton update rate** are off by default. Turn them on one at a time and try your game with players.
- **Remove fallen objects** draws an invisible box around the map, the set distance bigger on every side, and removes objects that stay outside it for 5 seconds with no player near. Nothing is added to the map, and players and what they ride are never touched. Leave it off for games played far outside their map (space, endless worlds).
- **Settle restless objects** puts objects to rest that jitter in place without going anywhere. A push wakes them.
- **Light particles**: the server only keeps track of how long particles live instead of moving them. Players see no difference.
- **Warm-up:** right after a start, while nobody is on, the server loads what the first player needs (their model, animations, starting items). Without it that happened at the moment of joining, and the server stood still for seconds. It learns which files those are from the first join of each game (`.supervisor/.warmup.json`). `SBOX_WARM_UP=false` turns it off.
- **Joining stays quick:** a player's game waits 3 seconds for the server's first answer before it tries again. If the server ever stops for more than a second, the console says "Join watch".
- What costs a server most: animated characters, moving ragdolls and particle effects. Props that lie still cost next to nothing.
