# Server Configuration & Dashboard

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **GET STARTED** · v1.0.24

---

## The dashboard

Select a server row before using its controls. **Search** and the status filter help you find entries.

- **Installed Servers / Running Now:** Summary of registered and running servers.
- **CPU / RAM cards:** Overall host usage, not just the Synix application's usage.
- **Activity & Diagnostics:** Operational progress and messages that need attention.
- **Readiness:** Checks for the selected server and explanations of remaining issues.
- **Server Options:** Context-dependent actions such as folders, logs, updates, backups, connection tests, mods, and game-specific tools.
- **Configure:** Edit the selected server's settings.
- **Start / Restart / Stop:** Run the managed lifecycle workflow.

Double-click a server row to inspect its details. Use the resource-monitor view for per-server process information. Closing a details or monitoring window does not stop the game server.

A launched process is not necessarily ready for players. Some games take time to load worlds or finish an external setup.

## Create, import, or browse

**Add Server** offers creation, importing an existing installation, and browsing the Game Support Catalog.

- **Create:** Prepare a new supported installation.
- **Import:** Register existing files without moving or reinstalling them. See [Importing Existing Servers](https://github.com/ubidzz/Synix-Control-Panel/wiki/Importing-Existing-Servers).
- **Catalog:** Check the profile's capabilities and verification information before choosing a game.

## Beginner and Advanced mode

The setup window's **Mode** button switches between Beginner and Advanced presentation. Beginner mode simplifies networking and installation controls; Advanced mode exposes additional technical options.

Switching mode is a presentation change, not a reason to erase existing values. Advanced settings still require valid game-specific input.

## Setup pages

| Page | What to review |
|---|---|
| General | Server name, game, edition/version/loader where supported, and available gameplay settings |
| Security | Supported player/admin passwords, tokens, and security options |
| World Generation | Supported world, seed, map, mode, and related values |
| Network & RCON | Game/query/admin ports and supported connection settings |
| Automation | Backup/update-on-start and scheduled-maintenance options |
| Discord | Optional notification destinations and event routing |
| Install & Launch | Server folder, launch requirements, and supported advanced arguments |

Fields are enabled according to the selected definition and edition. A disabled field is not necessarily broken: the game might not use it, might require an in-game setting, or might not expose that feature to Synix.

Game keys, command syntax, map identifiers, and values sent to a server remain unchanged when the interface language changes.

## The four setup checkpoints

**Server details → Required settings → Review → Save server**

The strip helps you navigate setup and find required input. It is not SteamCMD's download percentage or an installation timeline. **Review is optional**; valid required settings determine whether saving is available.

The older Configuration Support banner has been removed. Use the active page's guidance, validation message, catalog details, and Readiness instead.

## Start, stop, and restart

- **Start** performs applicable prerequisite and port checks, installation/preparation, configured pre-start maintenance, and launch.
- **Stop** records an intentional stop and attempts the supported graceful shutdown path. If necessary, a staged process-group fallback can terminate the remaining server processes.
- **Restart** coordinates the stop and subsequent start to avoid duplicate instances.

Save important progress before maintenance. A forced shutdown fallback cannot guarantee that a game has saved every pending change.

Use Synix's controls rather than killing the process externally: an unexpected exit can trigger watchdog recovery. External deployments such as [Dune](https://github.com/ubidzz/Synix-Control-Panel/wiki/Dune:-Awakening-Server-Guide) have different lifecycle limits.

## Server Options

Available actions depend on the game, current state, and supported controller. Examples include:

- Open server folder, backup folder, configuration editor, or latest game log.
- Update or validate game files.
- Create or restore a server backup.
- Run supported local/public connection checks.
- Open the [Mod & Plugin Manager](https://github.com/ubidzz/Synix-Control-Panel/wiki/Mods-and-Plugins).
- Open [Minecraft console/player tools](https://github.com/ubidzz/Synix-Control-Panel/wiki/Minecraft-Server-Guide) or the [Satisfactory Control Center](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center).

Do not assume every game supports RCON, a player-name list, or the same network test.

## Advanced launch-file export

Where the profile supports it, an exported launch file lets you start the game outside Synix. Review it before sharing: it can contain usable passwords or tokens required by the game.

Do not run an exported launcher alongside Synix's Start action for the same server. An exported batch file does not reproduce all of Synix's monitoring, locking, maintenance, or shutdown coordination.

See [Configuration Editor](https://github.com/ubidzz/Synix-Control-Panel/wiki/Configuration-Editor) and [Networking & Port Forwarding](https://github.com/ubidzz/Synix-Control-Panel/wiki/Networking-&-Port-Forwarding) before editing advanced settings.
