# Synix v1.0.25

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **RELEASE GUIDE**

[Download v1.0.25](https://github.com/ubidzz/Synix-Control-Panel/releases/tag/v1.0.25) · [Previous release: v1.0.24](https://github.com/ubidzz/Synix-Control-Panel/wiki/Release-v1.0.24)

Version 1.0.25 expands the existing Minecraft and mod-management tools and improves consistency across setup, configuration, backups, updates, and recovery.

## New and expanded

### Minecraft Control Center

A unified workspace for Java and Bedrock with Overview, Console, Players, Settings & files, Worlds, Mods & plugins, Backups, Schedules, Change recovery, and Diagnostics.

Java runtime choices include Vanilla, Fabric, Forge, NeoForge, Paper, and Purpur where compatible builds are available. Supported runtime changes are staged, reviewed, and recorded without automatically starting the server.

Complete server ZIPs and supported Modrinth .mrpack files can be imported with preview, metadata checks, and recovery records. Worlds can be imported into new folders and activated separately.

[Complete Minecraft guide](https://github.com/ubidzz/Synix-Control-Panel/wiki/Minecraft-Server-Guide)

### Source-first mod and plugin import

**Import ZIP / folder** starts by reading a downloaded ZIP, mod file, or extracted folder. It matches known package layouts to the selected game/loader and previews source paths, destinations, and replacements.

Unknown layouts can use a confirmed server-scoped destination with file types derived from the package. Advanced import locations remain available, but are not required before choosing the source.

The review explains compatibility, destination, activation, and recovery. Package reading does not execute supplied installers or start a server.

[Import guide](https://github.com/ubidzz/Synix-Control-Panel/wiki/Mods-and-Plugins)

### Game-specific mod guidance

**Mod support & setup** provides methods, notes, evidence dates, and source links for the database's games.

The bundled catalog covers 227 game definitions: 100 have documented server-side mod methods and 127 need further verification. This is documentation coverage, not a claim that 100 automatic installers or 227 live-tested mod systems exist.

ARK package readers distinguish ASA's CurseForge metadata/content from ASE's Workshop packages and extract supported provider IDs for review. They do not perform offline ARK ZIP deployment.

Empyrion supports complete scenarios and server-mod packages, with scenario/world selection as a separate action.

[Game Mod Support](https://github.com/ubidzz/Synix-Control-Panel/wiki/Game-Mod-Support) · [ARK](https://github.com/ubidzz/Synix-Control-Panel/wiki/ARK-Mods-and-Provider-IDs) · [Empyrion](https://github.com/ubidzz/Synix-Control-Panel/wiki/Empyrion-Scenarios-and-Server-Mods)

### Configuration formats and world setup

Format-aware YAML editing adds supported nested mappings, indented lists, and single-line values while preserving layout/comments. Complex unsupported YAML forms are refused.

Setup includes supported seed-generation behavior and game-template improvements. Existing worlds are not regenerated merely by changing a seed.

## Updated workflows

### Review before save

Passing required setup checks now leads to **step 3 — Review**. Save Server/Save Changes is enabled only after the current summary has been displayed. Later changes require another review.

[Setup and dashboard](https://github.com/ubidzz/Synix-Control-Panel/wiki/Server-Configuration-&-Dashboard)

### Configuration and Synix stay aligned

Saving supported game configuration files updates mapped common fields in the selected server entry and servers.json, including supported passwords, ports, player limits, and world information.

Mappings are game/file/section/key-specific. Unknown settings are not guessed or copied into unrelated fields. Save detects external file changes and has coordinated failure/recovery handling.

Full backup restore uses the same game mappings to refresh Synix's shared information. Minecraft also refreshes runtime/change-history information.

[Configuration Editor](https://github.com/ubidzz/Synix-Control-Panel/wiki/Configuration-Editor)

### Backup, update, and restore safety

A requested pre-start or maintenance backup must succeed before an update/start continues; a requested update must succeed before launch.

Custom backup destinations are not silently replaced when unavailable. Completed new backups are preserved during retention cleanup, including locked-old-file failures and unusual timestamps.

A restore with unfinished settings synchronization retains its recovery state and blocks Start. Once the reported issue is corrected, Start retries the synchronization before attempting launch.

[Workflow Safety & Recovery](https://github.com/ubidzz/Synix-Control-Panel/wiki/Workflow-Safety-and-Recovery) · [Backups](https://github.com/ubidzz/Synix-Control-Panel/wiki/Backups-Restore-and-Transfers)

## Fixes and interface improvements

- Shared configuration edits now reach the appropriate Synix settings, including both ARK profiles, instead of leaving stale common fields.
- Player-limit refresh clears obsolete cached maxima where required.
- Minecraft player controls are consolidated in its Control Center rather than duplicated in Server Options.
- Minecraft inputs, dropdowns, review dialogs, diagnostic details, and console wrapping received interface fixes.
- Add-on imports show clearer guidance, full destination details, and recovery boundaries.
- Server deletion cleans up its associated Synix add-on bookkeeping/recovery data.
- Backup/update outcomes and partial restore failures are reported explicitly.
- Automated regression coverage was expanded for configuration sync, package reading/import, UI workflows, backup retention, and recovery.

These fixes do not turn an automated test pass into a live-game compatibility certification.

## Important limits

- Match the game, edition, runtime/loader, mod versions, dependencies, and client requirements.
- A CurseForge client manifest without actual server files is not a complete Minecraft server pack.
- ARK import-by-package is provider-ID discovery, not a local content upload or version pin.
- Metadata and malware checks cannot guarantee package safety or compatibility.
- File rollback does not undo world changes after playing.
- External saves and VM/database deployments may fall outside a server-folder backup.
- Synix remains a local Windows application, not a remote multi-tenant web panel.

## Updating and reporting problems

Close the running application before replacing it. Preserve C:/Synix and custom server data. Official packages include the Synix runtime; game prerequisites remain separate.

WinGet may become available after its independent manifest review/publishing process. Always use matching official installer URLs and hashes.

See [Installation](https://github.com/ubidzz/Synix-Control-Panel/wiki/Getting-Started-&-Installation) and [Troubleshooting](https://github.com/ubidzz/Synix-Control-Panel/wiki/Troubleshooting-&-FAQs). Include the version, game/runtime, action, and a redacted error/log excerpt when reporting a problem.

This guide describes the released [v1.0.25 source](https://github.com/ubidzz/Synix-Control-Panel/tree/v1.0.25). It is not a promise of unimplemented future functionality.
