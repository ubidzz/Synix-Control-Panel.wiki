# Mods & Plugins

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **GAME GUIDE** · v1.0.24

---

Open **Server Options → Mod & Plugin Manager** for a supported server.

Synix discovers installed content and helps manage supported local packages or provider IDs. It uses per-game/framework definitions, not a database containing every mod.

## Supported workflow types

| Game/framework | Typical content |
|---|---|
| Rust with Oxide/uMod | Supported plugin files in the framework's folders |
| Minecraft | Supported JAR mods or plugins in the detected loader/framework folders |
| 7 Days to Die | Supported local mod packages |
| ARK: Survival Evolved | Steam Workshop mod IDs |
| ARK: Survival Ascended | Provider/CurseForge mod IDs |

Some detected systems are read-only or need their framework installed first. The manager's status, install area, and safety checklist are the authority for the selected server.

## Install a local package

1. Back up the server, including its world and existing add-ons.
2. Stop it through Synix and wait for its process group to exit.
3. Open the manager and check the detected add-on system and destination.
4. Choose **Install From File** for a supported file or archive.
5. Review the package, destination, scan result, warnings, and confirmation.
6. Allow staging, backup, and installation to finish.
7. Refresh the list, restart through Synix if needed, and verify the game log and a client connection.

The simplified view reduces technical detail; it does not bypass safety checks.

Do not extract unreviewed archives directly over a live server to bypass an unavailable installation button.

## What the safety checks mean

The import workflow checks supported package layout and destinations. It blocks unsafe archive paths, symbolic links, prohibited scripts/executables, disguised libraries, oversized packages, duplicate destinations, and confirmed antivirus detections.

An unavailable or inconclusive Microsoft Defender scan is a **warning**, not a claim that malware was found. Conversely, a clean scan and a recorded SHA-256 hash do not prove that third-party code is trustworthy.

Mods run with the game server's Windows permissions. Obtain them from sources you trust and avoid unnecessary administrator access.

## Catalogs and provider IDs

**Browse Catalog** opens a supported provider website in your browser. It does not automatically download every dependency, install a complete modpack, or certify the selected content.

For provider-managed IDs, Synix manages the supported ID configuration while the game/provider handles content delivery. Content not yet downloaded by that provider cannot be pre-scanned by Synix.

## Removing or recovering changes

Stop the server before changes. Review **Remove Selected**, its target, and any rollback information before confirming. Synix records backup/rollback information for changes it performs; it cannot reconstruct every manual edit made outside the manager.

Keep independent server backups. Removing a mod can make a world unloadable or remove mod-owned content even when the files were removed correctly.

## Minecraft and Rust notes

Minecraft mods must match the edition, game version, loader, and dependencies. Java plugin-server packages and Forge/Fabric/NeoForge mods are not interchangeable. See [Minecraft Server Guide](https://github.com/ubidzz/Synix-Control-Panel/wiki/Minecraft-Server-Guide).

For Rust, the supported Oxide framework option is separate from individual plugin files. Framework updates and game updates can affect plugin compatibility; inspect the log after restarting.

## Empty list or disabled controls

Check the selected profile, install folder, framework detection, and whether the server is stopped. An empty table means no supported add-ons were discovered in the active locations, not that all files anywhere on disk were scanned.

Developer reference: [Mod-system definitions](https://github.com/ubidzz/Synix-Control-Panel/tree/v1.0.24/SynixApp/Database/ModSystems).
