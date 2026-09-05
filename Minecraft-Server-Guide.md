# Minecraft Server Guide

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **GAME GUIDE** · v1.0.24

---

Synix supports Minecraft **Java** and **Bedrock**, with edition-specific installation, configuration, launch, and connection behavior. The edition selector is part of Minecraft setup; Bedrock is not a Java mod loader.

## Create a Minecraft server

1. Choose **Add Server** and create a new server.
2. Select Minecraft and the correct edition.
3. For Java, choose the Minecraft version, supported loader, and compatible loader version.
4. Review the server name, world, native game mode, player limit, memory, and enabled network/security fields.
5. Save the entry and start it through Synix.
6. Review any Minecraft agreement or first-start prompt before accepting it.
7. Wait for the server to finish loading, then test joining with the matching client edition and version.
8. Create a backup before adding mods or inviting regular players.

Synix prepares the supported Java runtime and loader combination for Java servers. Bedrock uses the official Bedrock Dedicated Server package and does not use Java.

## Java loaders and mods

The integrated Java choices include **Vanilla, Fabric, Forge, and supported NeoForge releases for Minecraft 1.21 and newer**. The versions actually offered by the selector determine the supported combinations.

- Choose the loader required by the mods you intend to use.
- Match the Minecraft version, loader version, and mod versions.
- Check each mod's documentation for client-side requirements.
- Back up the world before adding/removing mods or changing Minecraft/loader versions.
- Do not assume Fabric, Forge, NeoForge, and plugin-server packages are interchangeable.

See [Mods & Plugins](https://github.com/ubidzz/Synix-Control-Panel/wiki/Mods-and-Plugins) for importing supported local files. A mods folder alone does not install a loader. A plugins folder alone does not turn Vanilla, Fabric, or Forge into a plugin-server implementation.

Opening a catalog in your browser is not automatic modpack installation or dependency resolution.

## Configuration

Synix manages supported values in `server.properties` and edition-specific settings, including applicable names, ports, player limits, world/seed options, and management settings.

Native mode choices are **Survival, Creative, and Adventure**. Game commands, property names, and values remain in the form Minecraft expects, regardless of the Synix interface language.

Use **Configure** for supported common fields and the [Configuration Editor](https://github.com/ubidzz/Synix-Control-Panel/wiki/Configuration-Editor) for file-level changes. Stop the server before changing on-disk settings that require a restart.

Do not overwrite an existing world with a new template as a troubleshooting shortcut.

## Console and player tools

Open the Minecraft console from **Server Options** for the selected server.

The available local command channel can be a Synix-managed console, supported localhost management, or optional RCON. This lets supported configurations keep a private command channel even when the visible server window is hidden.

Prepared actions can help with announcements, player lists, moderation, operators, allowlists, time, weather, saving, and shutdown. Availability depends on the edition and management interface.

**Player count and player names are different capabilities.** A query response may provide a count without an authenticated roster. Named-player management is available only when the active controller exposes it; an empty name table is not by itself proof that nobody is connected.

Use Synix's Stop/Restart controls for lifecycle changes so intentional stops are coordinated with the watchdog.

## Networking

Java and Bedrock do not use the same connection protocol. Use the selected edition's connection information and actual configured ports, not a copied port rule from another edition.

Keep optional RCON or management endpoints local unless you have a specific secured administration design. Public gameplay access does not require exposing an administrative endpoint.

See [Networking & Port Forwarding](https://github.com/ubidzz/Synix-Control-Panel/wiki/Networking-&-Port-Forwarding).

## Common problems

- **Loader versions do not load:** Check internet access and the selector's error. Do not invent a version string to bypass compatibility checks.
- **Server starts, then exits:** Read the game log for agreement, Java/runtime, memory, dependency, or mod errors.
- **Players cannot join a modded server:** Compare client/server Minecraft, loader, and required mod versions.
- **Console actions are unavailable:** Check that the server is running and that its supported management channel is configured.
- **Bedrock option is missing from a Java mod workflow:** Bedrock is a separate edition; Java mod loaders do not apply to it.

When reporting a problem, include the edition, Minecraft version, loader/version, and redacted log excerpt. Never include management passwords or authentication secrets.
