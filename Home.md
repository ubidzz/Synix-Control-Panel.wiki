# Synix Control Panel

<p align="center">
  <img src="https://raw.githubusercontent.com/ubidzz/Synix-Control-Panel/v1.0.25/SynixApp/Images/SyniX%20logo%20with%20glowing%20accents.png" alt="Synix Control Panel logo" width="144" />
</p>

Easy personal game-server hosting on Windows. This wiki covers the released **v1.0.25** application and its built-in game definitions.

[Download Synix](https://github.com/ubidzz/Synix-Control-Panel/releases/latest) · [What's new in 1.0.25](https://github.com/ubidzz/Synix-Control-Panel/wiki/Release-v1.0.25) · [Report a problem](https://github.com/ubidzz/Synix-Control-Panel/issues)

## Start here

| What you want to do | Start with |
|---|---|
| Install Synix and create your first server | [Getting Started & Installation](https://github.com/ubidzz/Synix-Control-Panel/wiki/Getting-Started-&-Installation) |
| Bring an existing server into Synix | [Importing Existing Servers](https://github.com/ubidzz/Synix-Control-Panel/wiki/Importing-Existing-Servers) |
| Find out why a server is not ready | [Server Readiness & First Start](https://github.com/ubidzz/Synix-Control-Panel/wiki/Server-Readiness-and-First-Start) |
| Change settings and keep Synix's display in sync | [Configuration Editor](https://github.com/ubidzz/Synix-Control-Panel/wiki/Configuration-Editor) |
| Add a downloaded mod ZIP or folder | [Mods & Plugins](https://github.com/ubidzz/Synix-Control-Panel/wiki/Mods-and-Plugins) |
| Recover files, worlds, or an interrupted operation | [Backups, Restore & Transfers](https://github.com/ubidzz/Synix-Control-Panel/wiki/Backups-Restore-and-Transfers) and [Workflow Safety & Recovery](https://github.com/ubidzz/Synix-Control-Panel/wiki/Workflow-Safety-and-Recovery) |

For a new server: install Synix, add the game, complete required settings, open **step 3 — Review**, save, run Readiness, and start. Confirm the expected world and a client connection before adding mods or enabling unattended maintenance.

## Everyday management

- [Server Configuration & Dashboard](https://github.com/ubidzz/Synix-Control-Panel/wiki/Server-Configuration-&-Dashboard): setup pages, review-before-save, lifecycle controls, and server options.
- [Configuration Editor](https://github.com/ubidzz/Synix-Control-Panel/wiki/Configuration-Editor): supported file formats, YAML, shared settings, repair, and failed-save recovery.
- [Networking & Port Forwarding](https://github.com/ubidzz/Synix-Control-Panel/wiki/Networking-&-Port-Forwarding): LAN/WAN access, ports, queries, and troubleshooting.
- [Maintenance & Watchdog](https://github.com/ubidzz/Synix-Control-Panel/wiki/Maintenance-&-Watchdog): pre-start backup/update, schedules, player waits, and crash recovery.
- [Backups, Restore & Transfers](https://github.com/ubidzz/Synix-Control-Panel/wiki/Backups-Restore-and-Transfers): coverage, verification, retention, full restore, and moving to another PC.
- [Workflow Safety & Recovery](https://github.com/ubidzz/Synix-Control-Panel/wiki/Workflow-Safety-and-Recovery): what happens when an operation cannot finish.
- [Settings, Languages & Privacy](https://github.com/ubidzz/Synix-Control-Panel/wiki/Settings-Languages-and-Privacy): themes, languages, protected credentials, and background operation.
- [Discord Notifications](https://github.com/ubidzz/Synix-Control-Panel/wiki/Discord-Notifications): event notifications and webhook safety.
- [Troubleshooting & FAQs](https://github.com/ubidzz/Synix-Control-Panel/wiki/Troubleshooting-&-FAQs): common problems and useful support reports.

## Games, mods, and plugins

| Guide | What it covers |
|---|---|
| [Minecraft Control Center](https://github.com/ubidzz/Synix-Control-Panel/wiki/Minecraft-Server-Guide) | Java/Bedrock, loaders and plugin runtimes, console, players, settings, modpacks, worlds, backups, schedules, recovery, and diagnostics |
| [ARK mods](https://github.com/ubidzz/Synix-Control-Panel/wiki/ARK-Mods-and-Provider-IDs) | Ascended/CurseForge versus Evolved/Steam Workshop, ordered IDs, and what importing a package actually does |
| [Empyrion](https://github.com/ubidzz/Synix-Control-Panel/wiki/Empyrion-Scenarios-and-Server-Mods) | Complete scenarios, separate world activation, server-code mods, updates, and rollback |
| [Rust](https://github.com/ubidzz/Synix-Control-Panel/wiki/Rust-Server-Guide) | Vanilla/Oxide, C# plugins, identity, Rust+, and update behavior |
| [Other game mod workflows](https://github.com/ubidzz/Synix-Control-Panel/wiki/Other-Game-Mod-Workflows) | 7 Days to Die, BeamMP, Conan Exiles, Valheim, and manually configured destinations |
| [Satisfactory Control Center](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center) | Optional local API connection, live settings, saves, console, and token safety |
| [Dune: Awakening](https://github.com/ubidzz/Synix-Control-Panel/wiki/Dune:-Awakening-Server-Guide) | External deployment, prerequisites, and VM/battlegroup limits |
| [Mods & Plugins](https://github.com/ubidzz/Synix-Control-Panel/wiki/Mods-and-Plugins) | Source-first import, package inspection, file preview, loader requirements, and recovery |
| [Game Mod Support](https://github.com/ubidzz/Synix-Control-Panel/wiki/Game-Mod-Support) | Every built-in game's documented mod methods or verification status, with references |
| [Game List](https://github.com/ubidzz/Synix-Control-Panel/wiki/Game-List) | 220 profiles after the Steam download audit, with package selectors, template ports and historical verification |

## Understand the limits

Synix is a **local Windows desktop manager**, not a multi-tenant web-hosting panel. It does not include a public relay or guarantee that a server is reachable through your router.

The corrected catalog has 220 game definitions, not 220 certifications. The retained mod-support entries document server-side methods for 97 games; 123 need further verification. The [September 29 Steam download audit](https://github.com/ubidzz/Synix-Control-Panel/wiki/Steam-Download-Audit) removes seven unusable installer profiles and corrects download selections. These changes require a new application build/release; the published v1.0.25 installer is unchanged. Neither a documented method nor a recognized package proves that every version, dependency, or mod combination works. A game can support mods without having an automatic Synix installation rule.

Opening a guide, reading a package, or preparing a change does not start a server. Apply/review confirmations explain the actual changes. Keep independent backups of important saves, especially those outside the installation folder.

Normal operation uses standard Windows permissions. Mods run with the game server's permissions; a scan is not a sandbox. Privacy Mode does not redact every game file or log. Network Guard is an experimental warning feature, not DDoS protection.

## Versions, contributions, and support

- Current release guide: [v1.0.25](https://github.com/ubidzz/Synix-Control-Panel/wiki/Release-v1.0.25).
- Historical release guide: [v1.0.24](https://github.com/ubidzz/Synix-Control-Panel/wiki/Release-v1.0.24).
- Contributors: [Development & Game Definitions](https://github.com/ubidzz/Synix-Control-Panel/wiki/Development-and-Game-Definitions).
- Project terms: [License](https://github.com/ubidzz/Synix-Control-Panel/blob/v1.0.25/LICENSE.md). Source availability does not remove personal/non-commercial-use and redistribution restrictions.
- Support: use **Settings → Report a Problem** or [GitHub Issues](https://github.com/ubidzz/Synix-Control-Panel/issues). Review everything before sharing; remove passwords, tokens, webhook URLs, and private server files.

Documentation reviewed September 28, 2026 against the v1.0.25 source. Follow the installed application's specific messages and current game-author instructions when they differ from a general example.
