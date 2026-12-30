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
| `!game [next\|start]` | What this server can do with the game that runs: places, map, what the game keeps about players, its round, its own events and settings, and what to look out for. No addresses, no players: made to be sent on when you ask somebody for help. `next`: the egg opened the server for this game and players only see an empty world: start again and do it another way. `start`: press the game's own Start button. |
| `!perf` | Performance right now: frame rate and slow frames (from the lag watch), main thread time per category (Physics, Update, Network, UI...), memory, garbage collection. |
| `!net` / `!net 10` | Connections with ping, quality and bandwidth. With seconds: which RPCs and synced values cost the most bandwidth over that time. |
| `!profile` / `!profile 15` | Records a profiler capture (1-30 s, default 5) and lists the slowest code with source files. Saved as a `.sprof` file you can download from the Files tab. |
| `!lag` | Lag report: frame times, recent stalls, how long joins took, and the last automatic profiler capture. |
| `!errors` | Errors since the server started, grouped by kind, with counts. `!errors all` adds warnings, `!errors warnings` shows only warnings, `!errors clear` resets the counts. |
| `!players` | Who is on right now, with Steam IDs. `!players history`: how many different players came in the last day, week and month, how many were new, the most at once, how long they stay. |
| `!events [category, player or words] [n]` | The [event log](#event-log): the last 20 things that happened, or n. `!events chat`, `!events moderation 50`, `!events Bobby`. |
| `!where [player]` | Where a player is right now: place, health, speed, what they sit in, whether there is a roof over them. Without a name everybody. |
| `!graph [hours]` | Players, frame rate, lag, processor and memory over the last 24 hours (or n) as small graphs in the console. |
| `!summary [hours] [discord]` | The last 24 hours (or n) in a few lines: players, lag, restarts, moderation. `!summary discord` posts it on Discord now, with the graph as a picture; every day with **Daily summary (Discord)**. |
| `!ban [here] <player> [time] [reason]` | Bans and kicks. The player is a name or a SteamID64, also someone who left. A name with spaces needs quotes when they are not on, or when somebody else is called like its first word. Time: `30m`, `12h`, `7d`, `2w` or `forever` (the default). Example: `!ban "Bad Guy" 7d prop spam`. |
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
| `!web [log]` | The addresses of the status page, the moderator page and the AI port, whether they are https, until when the certificate is good. See [Https](#https). |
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
| `.supervisor/events/<category>/<day>.log` | The [event log](#event-log): everything that happened, a folder for each category and a file for each day. |
| `.supervisor/history/<day>.csv` | The numbers behind the graphs, a line a minute; opens in Excel. Kept for 90 days. |
| `.supervisor/track/` | Where the players were in the last 24 hours, for the moderator page's way back in time. Not in panel backups. |
| `.supervisor/notes.json`, `watched.json` | The moderators' notes about players, and whom they want to be told about. |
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
- **Before something runs out**: memory that is nearly full, or that grows so fast that it will be full within an hour and a half
  (with the time it has left), less than 2 GB of disk space, and a processor limit that slows the game down are said in the console
  as `[health]`, in the event log and on Discord, once every six hours at most.
- **Daily summary (Discord)**: a time such as `09:00`, and once a day the last 24 hours come as a few lines: how many different
  players, how many for the first time, lag, restarts and crashes, moderation, with a picture of the day (players and the longest
  pauses). `!summary discord` sends it at once, to see whether it arrives.

## Event log

Everything that happens on the server is written down, sorted and kept for 30 days (**Keep the event log (days)**). Read it with
`!events`, on the [moderator page](#moderator-page), or as plain text files in `.supervisor/events/`, one folder per category and one
file per day. A line has the time, what happened, the SteamIDs of who took part and the place in the world, with tabs between them.

| Folder | What is in it |
|---|---|
| `players` | Joins (and who was here for the first time), leaves and how long they stayed, new names, and who did not get in, with the reason ("Server Full", a wrong password, what the game answered). |
| `chat` | The text chat, also lines that were held back and why, and what the server said. |
| `mod` | Bans, kicks, mutes, warnings, reports, renames, by whom and why; and what a game's own admin menu tells. |
| `life` | Spawns and deaths: who, by whom, with what. |
| `damage` | Who was hurt by whom, added up over a few seconds. |
| `objects` | What players spawned, built, undid or removed. |
| `items` | Weapons and items picked up, dropped, bought. |
| `moves` | Jumps, getting in and out of seats and the like. |
| `game` | Whatever else the game tells about. |
| `server` | Starts, stops, crashes, updates, scheduled jobs, **settings that were changed in the panel**, what was typed in the console, warnings about memory and disk. |
| `lag` | Every time the game stood still, how long, and with how many players on. |
| `errors` | New kinds of errors and warnings. |
| `access` | Sign-ins on the web pages, AI agents and RCON, with their addresses. |

- What happens inside the game comes from the game itself: s&box tells about hits and deaths, and a game can publish events of its own
  for add-ons (Sandbox has about 60: spawning, tools, undo, picking things up ...). The egg listens to all of them. A game that
  publishes nothing still shows joins, chat, deaths (from the players' health) and new objects with their owner.
- The same thing again within ten seconds is counted, not written again, and an event that comes more than 200 times a minute is only
  counted for the rest of it. A category stops at 20 MB a day; all of it together stays below 400 MB, the oldest days go first.
- Passwords and tokens are never written: they are cut out of typed commands, and a changed secret only shows as changed.
- **Event log** = `all` also writes what no player did (animals and machines that get hurt, objects the game makes); `off` writes nothing.
- The log holds what players wrote and did. If you run a community in the EU, say so in your rules and keep it no longer than you need.

## Deploy from GitHub

**Run as package** (`GIT_PACKAGE`, e.g. `republicrp.galactic_roleplay_v2`): a repository's `.sbproj` often says Org
`local`, which would make the server a different game from the published one (other save folder, every asset downloaded
from the server instead of Steam's CDN). With Run as package the server runs the repository's code under the published
name; the repository itself is not changed. A copy of Facepunch's Sandbox still calls itself `facepunch.sandbox`, and s&box, which brings
that game along itself, refuses a second one of the name: it runs as `local.sandbox` unless you give another name here. **`!git branch <name>`** switches branches right away (with Dev mode on,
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
- Not for a game that s&box brings along itself (since November 2026: Sandbox and Flatgrass). It refuses a second project with the same
  name, so those run as the published game, as without this setting. The same if s&box doesn't load the copy for any other reason.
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

## Games that need something special

Every game is made differently. What the egg does about it on its own:

- **"Server Full" with nobody on.** Some games never say how many players fit, and s&box then lets nobody in. The egg notices, restarts the server
  once with room for 32 and remembers that for this game. **Max players** goes before it.
- **Games that close servers they don't know.** A few games only run on servers their maker allowed. The console says so in the game's own words
  ("This account is not authorized ..."), and the server is not started over and over again. Ask the maker of the game.
- **Games that wait in their menu.** On a server nobody presses "Host". The egg sees that the game opened no server and reads the game's own code to find
  out how it does it, then does the same. In this order: the game's own Host button, the scene whose own component opens the server when it starts,
  or a server of the egg's making in the scene that looks like the one people play in (it has spawn points and notices when somebody joins).
  The console says which way it took, and the next start goes straight there.
- **And it checks that players get in.** Somebody who stays for a minute and a half proves the way. When the game turns three players away, or four leave
  again at once and nobody stays, the server starts once more with the next way, while nobody is on. `!game next` does that by hand, admins of the
  moderator page find the ways under *What works with this game*, and the setting **Host scene** takes a scene, or `off`. What was learned is in
  `.supervisor/host-ways.json`. Some games can only be hosted by a player: then the console says that nothing is left to try.
- **Games that need a map:** some games start in an empty hall that a map is loaded into, and with the setting **Map** empty nobody can join (Trouble in Terrorist
  Town) or players stand in nothing (DXRP). The egg notices, takes the map the game names itself, or the most played one made for it, and starts once more. The console says
  which. Fill in **Map** for another one; `none` there means none at all.
- **Nobody gets in:** when three players have left while the game was still loading for them and nobody has got in since the start, the console says so.
- **Games that wait for their host to press Start.** Strategy and party games often open a lobby first, where the host begins the match, and here the host is
  a server nobody sits at. The egg finds what the game's own Start button does and tells the players: when one of them types **`!start`** it presses it,
  also 60 seconds after the last player came (somebody alone gets three minutes). **Press Start** takes other seconds, or `off` = only when somebody
  asks. Moderators have a button for it on their page, the console has `!game start`. In our tests that brought matches of Globefront, Grain & Glory and
  HOCKAOS to life on a server. Such games count the server as a player of its own, who does nothing.
- **Open, but still in the menu.** A few games open a server and stay in their menu with it. The egg goes on to the scene people play in.
- **A map that does nothing.** When **Map** is set and the game shows another one, or none, the console and `!game` say so.
- **Big games on a slow line.** When Steam stops sending the game's files part-way, the server starts again by itself and goes on from what has arrived,
  up to five times.
- **Clockwork.** Events that a game sends several times a second (the tick of its wires) are named once in the event log and then left out.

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

A page on the web port, **`/catalog`** at the address of the moderator page (`!web` shows it). Sign in as an **admin of the moderator page**
(a name with a `*` in **Moderators**), or with the **MCP token**, which then stays in that browser tab only. **Catalog page** = false turns it off.

- **On top** what runs now, and what waits for the next start: *Restart now* (players are warned), *When nobody is on*, *Back to the panel's settings*.
- **Ran on this server**: the games of the last weeks with their pictures, so going back is one tap. A game shows when it ran here, for how many
  players, how long it loads, and whether it closed the server ("not authorized ...").
- **Games** and **Maps**: everything on sbox.game with search, the most played first. Tap one to read about it, then *Use this game* / *Use this map*.
- **Add-ons**: paste a Steam Workshop link or number. The page shows its name and whether it can be used; private or friends-only ones are left
  out by s&box and refused here. What sbox.game calls add-ons is loaded by the game itself (Sandbox's spawn menu), not by the server.

What you pick goes in `config/catalog.json` and is used **instead of** the panel's Game, Map and Workshop items (the
Workshop items are added to yours) until you clear it. Changes apply at the next restart, or press *Restart now*
(players get the usual warnings) or *When nobody is on*. **Back to the panel's settings** (or `!catalog clear`) goes back to the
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

Below it are two graphs, for the last day, week and month: how many players were on, and the lag (the longest pause of the game in
each step, while somebody was on). `/status/history?h=24` (or `168`, `720`) gives them as JSON. **Graphs on the status page** = false
leaves them out. They begin with the first start of this version: nothing was measured before.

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
report in `.supervisor/crashes/` says whether the game was busy (a loop) or waiting, and what each of its threads was doing. Long
loads don't count: it starts watching once the game has loaded. One known s&box problem on busy Linux servers, where its network code
locks up and the log fills with `Pended ack` lines, never recovers: the egg recognises it and restarts after 90 seconds.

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
| Daily summary (Discord) | empty | A time such as `09:00`: the last 24 hours as a graph and a few lines, once a day. |
| Event log | on | Write down everything that happens, by category and day: see [Event log](#event-log). `all`, `off`. |
| Keep the event log (days) | 30 | Older days are deleted. |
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
| Graphs on the status page | true | Players and lag over the last day, week and month. |
| Https for the web pages | auto | `auto` = https as soon as there is a certificate, `tunnel` = a free https address without a port or a domain, `off`: see [Https](#https). |
| Cloudflare tunnel token | empty | For a tunnel with an address of your own. |
| Web pages address (https) | empty | Only if a proxy of your own does the https: its address. |
| Moderators (web page) | empty | Names and passwords for the [moderator page](#moderator-page) at `/mod` on the web port; `*` before a name = admin of the page. |
| Network key | empty | [One page for several servers](#several-servers-one-page): the same secret on all of them. |
| Main server of the network | empty | On the others: the address of the main server's page. |
| Name in the network | empty | Short name of this server there, also for limits like `anna@rp`. |
| Live map | true | The world from above on the moderator page, and `!where`. |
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

Commands work in the panel console and, for admins with the `kick` permission, in the game chat.

**Games with a chat of their own** (Strike Force, for example) switch s&box's chat box off. The egg finds the call such a game sends its lines with and works with that chat: filter, mutes, `!report`, commands and the moderator page hear it, and what the server says (restarts, warnings, answers) is shown in it. The console says so at the start, `!game` says it under Chat, also when a game does it in a way the egg can't reach. A player always sees their own line, even when nobody else gets it.

- **Chat filter** (`on` by default): lines with slurs or hate, also in disguise, and spam (the same line three times, more than 8 lines in 15 seconds) are not passed on. Only the writer is told. The third held-back line within 10 minutes mutes them for 10 minutes. Words people talk about, history for example, are fine in chat although they aren't as a name. Swearing counts if **Swearing in names counts too** is on, and so do **Your own forbidden name words**. `slurs`, `spam` or `off` for less.
- **Mutes** (`!mute`) are for text. Voice goes past the server's rules: players can mute a voice for themselves by clicking the name in chat.
- **Warnings** (`!warn`): **Warnings before a ban** is `3 1d` by default, the third within 30 days bans for a day. `off` = only warnings.
- **Reports:** any player can write `!report <name> <what happened>` in chat. Nobody else sees it: it goes to the admins who are on, to the log and to Discord.
- **Kick idle players after (minutes)**: off by default. `20` = always, `20 full` = only while the server is full or has one place left. A warning comes a minute before. Admins stay. Games that don't send the players' input to the server are left alone.
- **Reserved places**: that many places stay free for admins and the SteamID64s you write behind the number.
- **Moderation log on Discord**: a webhook of its own for all of this; empty = the webhook for alerts.

### Moderator page

A page for your moderators, in a browser or on a phone, without giving them access to the panel: **`http://<server ip>:<web port>/mod`**
It is part of this server and starts with it: nothing else has to be installed or hosted. All it needs is a way in, a **Web port** or the
[tunnel](#https), which needs no port.

**The map** shows the world from above with everybody in it, twice a second. An arrow points the way a player looks, the line in front
says how fast they move, the dots behind where they were. A hollow arrow is under a roof.
- Tap a player to follow them and to open their card. Tap the ground for the coordinates and **Who was here?**: everybody who came that
  close in the last hours, and what happened there.
- **Look inside** takes the roof off above the player you follow, or cuts the world at any height: a floor plan with the walls.
- **What else to show**: objects with their owner (choose a player and theirs light up), and where people spend their time.
- **Back in time**: drag along the bar at the bottom, up to 24 hours back, and watch it again, also faster. The marks on it are reports,
  bans, deaths and restarts. *Show on map* at a report or an event goes to that moment, and *Link* copies an address that opens
  it for another moderator.

A dedicated server has no graphics, so there are no pictures from the game: the map is felt out from above with rays, a piece at a time when
somebody looks at it, a few thousandths of a second per frame at most. Nobody looking costs next to nothing. **Live map** = false turns it off.

**Beside it**
- **Players**: when the game waits for its host to press Start, a button that does it. Open reports first, then who is on, with health, speed and ping. *I'm on it* at a report shows the others that somebody takes care
  of it, and a sound can tell you about new ones while you play. **Find** looks through everybody who was ever here, by any name they had or by SteamID.
- **A player's card** has warn, mute, kick, ban, rename, a message only they see, a graph of when they were here in the last 14 days, warnings,
  notes that only moderators see, what they did last, and what their public Steam page says: how old the account is and whether Valve has
  banned it. *Tell us when they join* sends a word to the admins in the game and to Discord. The reasons your moderators write most are buttons.
- **What led up to it**: with every warning, mute, kick and ban the chat of the ten minutes before and what the player did are kept
  (`.supervisor/evidence/`, the last 500), also those from the console, the game or an automatic rule. Good to have when somebody complains weeks later.
- **Chat**, also the lines that were held back, and writing as the server. **Between moderators** is a chat players never see.
- **Events**: the [event log](#event-log), by category, player or word.
- **Bans** and mutes, with a search. **Server**: graphs of players, lag, frame rate, processor, memory and network for a day, a week or a month,
  and how many of the people who came for the first time this week left at once or came back.

**How to set it up**
1. Set a **Web port** (an extra allocation, TCP).
2. **Moderators (web page)**: a name and a password for each, `anna:first long password, ben:second long password`. At least 12 characters each,
   no commas or semicolons; ones that are easy to guess are refused. Everybody needs an own one: what they do is kept under that name.
3. Restart. The console prints the address.

A `*` before a name, `*chris:third long password`, makes an **admin of the page**: also restart the server (with the usual warning to the
players), change the map, open the game another way, see what each moderator did in the last 30 days, and read errors, crash reports, the console and who signed in. Nobody can type commands there, so a password
that gets out is not worth the whole server. Moderators can't see any of that, and nobody can act against an admin of the server.
Everything is in `.supervisor/bans-audit.jsonl`, shows in the console as `[mod]` and goes to the moderation log on Discord.
A sign-in lasts 12 hours. Ten wrong passwords in ten minutes block that address for half an hour; where the panel hides the real
address, signing in pauses for everybody after 300 wrong ones (who is signed in stays signed in). To take somebody out, delete the
name and restart.

The page should have https in front of it when it is used over the internet, otherwise a password can be read on the way: three ways are
under [Https](#https), one of them is a single setting. The console says it too as long as there is none. With a https address every
report on Discord has a link that opens the map at that moment.
Most games with a chat of their own show in it as well; `!game` says it when one doesn't. The chat is kept in `.supervisor/chat-log.jsonl` (about 1 MB, then it starts again)
and in the event log.

### Several servers, one page

With more than one server your moderators need only one page and one sign-in. One server is the **main one**: it has the page. The others connect to it by
themselves, so they need no web port and no address.

1. On the main server: a **Web port** or the [tunnel](#https), and **Moderators (web page)** as above.
2. **Network key** on *every* server, the main one too: the same 24 or more letters and digits, from a password generator.
3. **Main server of the network** on the *others*: the address of the main server's page, `https://mods.example.com` or `http://1.2.3.4:8080`. It stays
   empty on the main server.
4. **Name in the network** on each: something short, `rp`, `ttt`, `build`. Restart. The console says `[network] connected to the main server`.

The name at the top of the page then opens the list of your servers, with who is on and how many reports are open. A new report on any of them is heard
wherever you are. **Find** looks on all of them, a player's card says what your other servers know about them, a ban or its end can count for all of
them at once (a server that is off gets it when it is back, within a week), and **Between moderators** is one chat for everybody.

**Who may do what where** is written behind the name in **Moderators (web page)**:

| | |
|---|---|
| `anna:password` | a moderator on every server |
| `anna@rp+ttt:password` | only on these two; the others don't show |
| `*chris:password` | an admin of the page on every server |
| `ben@rp+*ttt:password` | a moderator on `rp`, an admin on `ttt` |

What somebody does is written down on the server where it happened, under their name. Each message between the servers is signed with the key, so nobody on
the way can give orders; with a `http://` address they could read along, so use https when the servers are not in the same place. Only the moderator page
goes through the network, no console and no files. This works without a network as well: the same list of moderators on several servers, each with
its own page and its **Name in the network**, lets everybody in only where their name says so.

### What the game itself knows

Games keep their own numbers about players. The egg finds them by what they are called (job, team, money, kills, level, the name somebody
goes by in a roleplay game) and by whom they belong to, without anything in the game being made for it. You get them

- on the moderator page: in the list, on a player's card, and the round ("Round 3, 2:31 left") beside the server's name. Switches like god mode
  and noclip are marked in yellow. Admins of the page can open **Everything the game keeps about them**.
- in the console: `!players`, `!who`, `!status`.
- in commands: `!kick "John Doe"` finds a player by the name in the game too, and so does `!report` in chat.
- in the event log: a new job, team or name, god mode and noclip on or off, and **odd gains**: money or points that grow ten times as much at once
  as anybody's ever did on this server.

In games with secret roles (Trouble in Terrorist Town, Murder) only admins of the page see roles and teams, and they are not in the event log.
A game that keeps such things in a way of its own shows nothing; everything else works all the same.

### Https

Three ways, the first one that fits:

1. **No domain, or no port to spare: a tunnel.** Set **Https for the web pages** to `tunnel` and restart. The server then opens a way out to
   Cloudflare, who give it an address like `https://four-random-words.trycloudflare.com`. No account, no Web port. The address is a new one after
   every start; `!web` shows it, and the moderation log on Discord gets it as soon as it opens. That can take a quarter of an hour: Cloudflare is slow
   to publish new addresses at times. They call them a trial without any promise. For one
   that stays, make a tunnel in your own Cloudflare account (Networks > Tunnels), put its token into **Cloudflare tunnel token** and give the tunnel
   a public hostname with the service `http://localhost:<Web port>` (`http://localhost:8080` without a Web port). The program for it (cloudflared,
   40 MB) comes from Cloudflare and is checked against their checksum. Some hosts don't allow tunnels: ask yours.
2. **A certificate.** Put `fullchain.pem` and `privkey.pem` into the folder `certs` in the file manager. The Web port speaks https from then on,
   under the name in the certificate, and still answers http: browsers are sent over. A renewed file is taken up while the server runs.
3. **The panel's web server** (for whoever runs the machine). One block in nginx gives every server on the node a https address, for example
   `https://27030.sbox.example.com/mod` for the Web port 27030:

   ```nginx
   server {
       listen 443 ssl;
       server_name ~^(?<webport>27\d\d\d)\.sbox\.example\.com$;          # only the ports you give out as web ports
       ssl_certificate     /etc/letsencrypt/live/sbox.example.com/fullchain.pem;      # for *.sbox.example.com
       ssl_certificate_key /etc/letsencrypt/live/sbox.example.com/privkey.pem;
       location / {
           proxy_pass http://203.0.113.5:$webport;       # the IP of the node's allocations
           proxy_set_header Host $host;
           proxy_set_header X-Forwarded-For $remote_addr;
           proxy_set_header X-Forwarded-Proto https;
       }
   }
   ```

   Then fill in **Web pages address (https)** at each server. With Caddy it is `play.example.com { reverse_proxy 203.0.113.5:27030 }`.
   Never put these pages under the panel's own name or in a folder of it: whoever owns a server could then act in the panel with the login of
   anybody who opens the page. For the same reason every server gets a name of its own, as above.

   On a machine where all servers are yours, a mount can hand the node's certificate to the server instead: a folder with both files, readable for
   the servers' user, mounted read-only at `/certs`. Not with servers of other people: they could read the key.

`!web` shows the addresses, until when the certificate is good and how the tunnel is doing; `!web log` what the tunnel said last.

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
