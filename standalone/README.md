# GameForge s&box eggs (HostMyNet)

Standalone eggs for running an s&box dedicated server on Pterodactyl or Pelican: each server installs s&box itself
with SteamCMD. The older Wine egg with a baked-in server is in the rest of this repository.

| Egg | Image | When to use it |
|---|---|---|
| `egg-sbox-linux-standalone.json`: s&box (Linux native) | `ghcr.io/phasedexistence/sbox-server:linux` | Default. Installs anonymously: no Steam account needed. |
| `egg-sbox-wine-standalone.json`: s&box (Windows build under Wine) | `ghcr.io/phasedexistence/sbox-server:wine` | When a game misbehaves on Linux. Needs a Steam account that has claimed s&box (free), because Steam doesn't install the Windows build anonymously. Uses about twice the idle CPU. |

## Install
1. Download the egg from the [latest release](https://github.com/PhasedExistence/gameforge-sbox-egg/releases/latest).
2. Import it:
   - Pterodactyl: Admin → Nests → Import Egg.
   - Pelican: Admin → Eggs → Import. Pelican can also import from the release link and check it for newer versions.
3. Create the server with two allocations: the game port, and the next port up for queries.

The server installs s&box with SteamCMD on first start and updates it on restart, so engine updates don't need a new
image or egg.

## Panel variables
- **Game:** game or map, server name, max players, password, game server token, Workshop collection or items, host scene
  for menu-only games, s&box branch.
- **Admins:** SteamID64s written to the engine's `config/users.json`, with the permissions you choose.
- **Players:** banned players (kicked on connect; long lists in `.supervisor/bans.txt`) and an optional allowlist for
  private servers.
- **Running it:** server.cfg, commands after start, scheduled jobs (restarts, announcements, console commands) with
  restart warnings, a welcome message, network tick rate, asset download limits, direct connect (join by IP, lower
  ping), update behaviour, time zone.
- **Wipes:** change the Wipe ID to wipe the game's save data at the next start; a backup is kept.
- **Remote control:** Source RCON on an extra port (password, lockout after wrong tries, every command logged).
- **Console and Discord:** hide noisy console lines, network name, optional Discord event and chat-relay webhooks.

Each variable's description in the panel explains it.

## Files the server writes for you
- `.supervisor/game-settings.txt`: every setting and command the running game defines, with current values and help,
  refreshed each start. Set any of them in Extra launch settings or `core/cfg/server.cfg`.
- `.supervisor/players.log`: every join and leave (time, SteamID64, name).
- `.supervisor/supervisor.log`: starts, stops, updates, crashes and what the panel variables did.

## Images
Built on every change and weekly (Ubuntu security updates, fresh SteamCMD). Dated tags, `linux-YYYYMMDD` and
`wine-YYYYMMDD`, let you pin or roll back.
