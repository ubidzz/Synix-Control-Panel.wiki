# v1.0.24 Highlights

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **RELEASE GUIDE** · v1.0.24

---

See the [official release and downloads](https://github.com/ubidzz/Synix-Control-Panel/releases/tag/v1.0.24). This page connects the release's features to practical setup guides rather than duplicating every code change.

## Getting started and everyday management

- [Guided server setup](https://github.com/ubidzz/Synix-Control-Panel/wiki/Server-Configuration-&-Dashboard), with Beginner/Advanced presentation and four setup checkpoints.
- [Readiness checks and first-start guidance](https://github.com/ubidzz/Synix-Control-Panel/wiki/Server-Readiness-and-First-Start).
- [Importing existing supported server installations](https://github.com/ubidzz/Synix-Control-Panel/wiki/Importing-Existing-Servers).
- A searchable Game Support Catalog with capability and local verification information.
- Improved coordination of launchers, consoles, child processes, stop/restart operations, and recovery.

## Game-specific tools

- [Minecraft Java and Bedrock](https://github.com/ubidzz/Synix-Control-Panel/wiki/Minecraft-Server-Guide), supported Java loaders, console commands, native modes, and available player-management channels.
- [Satisfactory Control Center](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center), including one-button local token generation/capture/verification, player counts, API settings, saves, and advanced commands after game-owned initial setup.
- [Mod & Plugin Manager](https://github.com/ubidzz/Synix-Control-Panel/wiki/Mods-and-Plugins), supported local package workflows, provider IDs, checks, and rollback records.
- Updated built-in game configuration definitions and templates.

## Safety, maintenance, and usability

- [Smart Maintenance](https://github.com/ubidzz/Synix-Control-Panel/wiki/Maintenance-&-Watchdog) with configured player waiting, backup/update options, and restart coordination.
- [Backup/restore and transfer workflows](https://github.com/ubidzz/Synix-Control-Panel/wiki/Backups-Restore-and-Transfers), integrity checks, staging, and supported encrypted credential transfer.
- [Expanded interface translations](https://github.com/ubidzz/Synix-Control-Panel/wiki/Settings-Languages-and-Privacy) in English, French, German, and Spanish; Help and technical output remain English.
- Improved reports, diagnostics, and UI consistency, including rounded-card rendering and organized setup layouts.

## Installation change

Use **SynixSetup.msi**, **WinGet package ubidzz.Synix**, or **Synix.Control.Panel.exe**.

Official releases include the .NET 10 runtime. If upgrading from an old v1.0.20-or-earlier Inno Setup installation, follow the [MSI migration instructions](https://github.com/ubidzz/Synix-Control-Panel/wiki/Getting-Started-&-Installation).

Do not delete `C:\Synix` to update or reinstall the application.

## Current boundaries

Synix remains a local Windows desktop manager, not a hosted web control panel or RCON replacement for every game. Game-owned setup, external deployment services, account requirements, and mod compatibility still matter.

A listed profile or local verification result is not a certification of every server version. Report compatibility problems through [GitHub Issues](https://github.com/ubidzz/Synix-Control-Panel/issues) or the built-in reporting page, with secrets removed.
