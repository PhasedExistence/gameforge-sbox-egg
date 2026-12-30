# GameForge s&box eggs (HostMyNet)

Standalone eggs for running an s&box dedicated server on Pterodactyl or Pelican: each server installs s&box itself
with SteamCMD. The older Wine egg with a baked-in server is in the rest of this repository.

| Egg | Image | When to use it |
|---|---|---|
| `egg-sbox-standalone.json`: s&box (recommended) | either, picked in the Startup tab's image dropdown | One egg for both: choose *Linux native* or *Windows build under Wine* per server. |
| `egg-sbox-linux-standalone.json`: s&box (Linux native) | `ghcr.io/phasedexistence/sbox-server:linux` | Default. Installs anonymously: no Steam account needed. |
| `egg-sbox-wine-standalone.json`: s&box (Windows build under Wine) | `ghcr.io/phasedexistence/sbox-server:wine` | When a game misbehaves on Linux. Installs without a Steam account (Steam allows that since December 2026). Uses about twice the idle CPU. |

## Install
1. Download the egg from the [latest release](https://github.com/PhasedExistence/gameforge-sbox-egg/releases/latest).
2. Import it:
   - Pterodactyl: Admin → Nests → Import Egg.
   - Pelican: Admin → Eggs → Import. Pelican can also import from the release link and check it for newer versions.
3. Create the server with one allocation, the game port. Only **Direct connect** (join by IP) needs a second one, the next port up.

The server installs s&box with SteamCMD on first start and updates it on restart, so engine updates don't need a new
image or egg.

## Panel variables
- **Game:** game or map, server name, max players, password, game server token, Workshop collection or items, s&box branch.
- **Any game** ([details](COMMANDS.md#games-that-need-something-special)): a game that waits in its menu gets its server
  opened by the egg, the way the game itself would do it, and the egg checks that players get in and tries another way if they don't; one that names no number of players gets 32 places instead of "Server Full", one that closes servers it doesn't know
  says so in the console. `!game` tells what works with yours.
- **Admins:** SteamID64s written to the engine's `config/users.json`, with the permissions you choose.
- **Map rotation:** a list of maps and how many hours each stays; the map changes only while nobody is on. `!maps` shows and changes it.
- **Mount games:** `gmod hl2 css tf2` gives Sandbox-style servers the content of those games: the egg downloads the files
  (no Steam account needed) and sets the engine up. Hosts can keep one shared copy per node at `/mnt/game-content`.
- **Player names:** slurs and hate (and, if you want, swearing and words of your own) are renamed or not let in, players can't
  pose as the server, and `!rename` gives a player another name.
- **Moderation** ([details](COMMANDS.md#moderation)): bans, mutes, warnings that add up, `!who`, `!report` for players, a filter for slurs
  and spam in chat, idle players, reserved places, and a log of all of it on Discord.
- **Players:** banned players (kicked on connect; long lists in `.supervisor/bans.txt`) and an optional allowlist for
  private servers.
- **Running it:** server.cfg, commands after start, scheduled jobs (restarts, announcements, console commands) with
  restart warnings, a welcome message, network tick rate, download speed for joining players, direct connect (join by IP, lower
  ping), update behaviour, time zone.
- **Lighter when empty:** after two minutes with nobody on, the frame rate drops from 60 to 30 (the first player brings it
  back); worker threads follow the server's CPU limit; restarts and updates skip the chat countdown when nobody is on.
  In our test an empty Sandbox server went from 12.6% to about 6% of a core and used ~0.5 GB less memory.
- **Wipes:** change the Wipe ID to wipe the game's save data at the next start; a backup is kept.
- **Dev mode (local projects):** host a project you uploaded (`/home/container/<folder>/<name>.sbproj` as the Game) before
  it's published: players get its code and missing files from your server, server-only code (`#if SERVER`,
  `*.Server.cs`) stays on the server, and code you edit on the server hotloads on the server and on players already in
  it within a few seconds (a change waits while someone is still joining, then applies). Turn it on with the Dev mode variable or a `dev-mode.txt` file in the server folder. Assets
  still need compiling in the editor before you upload them.
- **Remote control:** Source RCON on an extra port (password, lockout after wrong tries, every command logged).
- **Panel commands, monitoring and AI agents** ([full list: COMMANDS.md](COMMANDS.md)): type `!help` in the panel console.
  `!status`, `!perf`, `!profile` (records the slowest code with source files), `!lag`, `!errors`, `!net`, `!players`, `!where`, `!events`, `!graph`, `!cs` (C# in the live game).
  An error watch groups every warning and error by kind (`.supervisor/errors.log`); a lag watch times every server frame,
  logs stalls (`.supervisor/lag.log`) and records a profiler capture by itself when lag repeats; both can alert Discord.
  C# startup scripts in `scripts/` run after every game load. Remote MCP lets an AI agent (Claude Code or any MCP client)
  watch and manage the server through the token-protected web port, read-only by default.
- **Deploy from GitHub** ([details](COMMANDS.md#deploy-from-github)): run your game straight from a repository branch
  (e.g. a `server` branch with ready builds) or from GitHub Releases. Updates come at start, on a timer, or instantly on
  push through a signed webhook, and go live when you choose: right away, when the server is empty, at the next restart,
  at a set time, or only on `!git apply`. `!git pause` holds pushes back, `!git rollback` goes back a version.
- **Updates on your terms:** new s&box builds and newer versions of the game, map or Workshop items are noticed and the
  server updates when you choose (right away with warnings, when empty, at the next restart, at a set time, or by hand).
- **Hotload game updates** ([details](COMMANDS.md#hotload-game-updates)): for a game from sbox.game, a new version that
  only changes code is hotloaded on the server and on everyone connected, with no restart. The server runs an unpacked
  copy of the game (code from sbox.game, files from its Workshop item, hardlinked so no extra disk); anything more than
  a code change still restarts when you choose.
  A build that fails to install is reported once instead of retried in a loop. Staging installs without a Steam account too; if Steam refuses,
  Linux updates take longer and need ~10 GB of free space (see COMMANDS.md).
- **Games and maps** ([details](COMMANDS.md#catalog-pick-games-maps-and-add-ons)): a page on the web port (`/catalog`) with every game and map on sbox.game, Workshop add-ons, and
  what ran on this server before, to change the game with two taps, for admins of the moderator page. Also `!catalog` in the console.
- **Stays in the server list:** games with long names and scene paths no longer drop out of the in-game server list
  (Steam cuts game tags at 127 bytes; the egg reorders them after each load when needed). `!disk` shows what fills the disk.
- **Test copy:** `!test start` runs a second copy of the game beside the live server (shared install, own saves and
  password, joined by Steam ID), with memory and time limits so the live server always comes first.
- **Polite to Steam, sbox.game, GitHub and Discord:** rate limits respected, retries with growing waits.
- **Fast downloads:** SteamCMD is kept on IPv4, where Steam's downloads are many times faster than over IPv6.
- **Steam Guard in the console:** when Steam asks for a code, type `!guard 12345` in the console; no restart race.
- **Moderator page** ([details](COMMANDS.md#moderator-page)): part of the server, nothing else to install. Your moderators sign in on the web port, also from a phone, and see the world from
  above with everybody in it, live and up to a day back, the chat, reports, notes, everybody who was ever here and everything that happened; they can warn, mute, kick
  and ban, without access to the panel. Works with any game, and shows what the game itself keeps about a player: job, team, money, score, god mode.
- **One page for all your servers** ([details](COMMANDS.md#several-servers-one-page)): the others connect to your main server by themselves, without a port of
  their own. One sign-in, a list of your servers with players and reports, find a player or ban on all of them at once, and who may do what on which server.
- **Https for these pages** ([details](COMMANDS.md#https)): a certificate in the file manager, a block for the panel's web server, or a free Cloudflare
  tunnel that needs no extra port at all.
- **Event log** ([details](COMMANDS.md#event-log)): joins, chat, deaths, who built or took what, moderation, restarts, changed settings, lag:
  everything that happens, sorted by category and day, in plain files, in the console (`!events`) and on the moderator page.
- **Status page:** a read-only page with graphs of players and lag, and `/status` JSON on the web port for your website or Discord bot.
- **A word before something runs out:** memory that will be full soon, little disk space, a processor limit that slows the game down; and
  if you like, the last 24 hours as a graph and a few lines on Discord every day.
- **Server type presets:** public, private, dev or event, filling in sensible settings you haven't changed.
- **Frozen servers restart:** when the game stands still for five minutes (an endless loop in a script or add-on), it is
  restarted, with a report that says what the game was doing.
- **Crash reports:** every crash gets a report with the reason in plain words (out of memory, killed, segfault...);
  `!crashes` lists them.
- **Smaller backups:** a `.pteroignore` keeps the s&box install, caches and logs out of panel backups.
- **Secrets stay out of the game:** passwords, tokens and webhooks are removed from the game process's environment, so
  game code, addons and Workshop packages can't read them.
- **Console and Discord:** hide noisy console lines, network name, optional Discord event and chat-relay webhooks.

Each variable's description in the panel explains it.

## Files the server writes for you
- `.supervisor/game-settings.txt`: every setting and command the running game defines, with current values and help,
  refreshed each start. Set any of them in Extra launch settings or `core/cfg/server.cfg`.
- `.supervisor/events/`: everything that happened, by category and day.
- `.supervisor/history/`: the numbers behind the graphs, a line a minute.
- `.supervisor/players.log`: every join and leave (time, SteamID64, name).
- `.supervisor/supervisor.log`: starts, stops, updates, crashes and what the panel variables did.
- `.supervisor/crashes/`: a report for each crash.
- `.supervisor/git-deploy.log`: every GitHub update and webhook call.

## Licence
The standalone eggs and the GameForge s&box images are licensed under the
[PolyForm Noncommercial License 1.0.0](LICENSE): free for personal, hobby, educational and other non-commercial use.
The web pages use the typeface B612 (The B612 Project Authors, SIL Open Font License 1.1, its text is in the image beside the fonts).

**Commercial use needs written permission.** That includes selling or renting servers that run these eggs or images,
or building a hosting product on them. Ask at hearth@hostmynet.com.

## Images
Built on every change and weekly (Ubuntu security updates, fresh SteamCMD). Dated tags, `linux-YYYYMMDD` and
`wine-YYYYMMDD`, let you pin or roll back.
