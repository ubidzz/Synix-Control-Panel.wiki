# Configuration Editor

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **MANAGE & MAINTAIN** · v1.0.24

---

Use **Configure** for common server settings. Use the configuration-file action in **Server Options** when you need to inspect or edit the game's actual files.

Synix has format-aware handling for supported INI/properties, JSON, XML, and other profile-specific configuration formats. Not every text file or game option has a managed editor.

## A safe editing workflow

1. Stop the server before changing on-disk settings that it reads at startup or rewrites while running.
2. Create a backup and confirm the selected server and file.
3. Read the game's comments and current values.
4. Change only the settings you understand.
5. Review validation errors and warnings.
6. Save, restart through Synix, then check the game log and connection.

Do not translate configuration keys, enumerated values, map names, launch switches, or console commands. A translated Synix interface does not change the language expected by the game.

## Managed settings and templates

A profile may provide complete built-in templates, use files the game generates at first start, or require manual/game-owned setup.

Synix updates supported managed values rather than treating every line as replaceable. Missing required tags can be reported for repair instead of silently overwriting the entire file.

When a newer managed template revision is applied to an existing configuration, Synix keeps a one-time `.synix.before-template-v<revision>.bak` copy. The editor also provides applicable validation and recovery workflows.

A full reset is different from a normal save. Read its confirmation because restoring template defaults can remove custom configuration.

## Validation has limits

A syntactically valid file can still contain a game-specific combination that does not work. A game update or mod can introduce options Synix does not know about.

- Check the exact setting name and format required by that game version.
- Keep an untouched backup before attempting a repair or reset.
- Do not run repeated resets to troubleshoot missing runtime dependencies.
- Use the latest game log to see whether the game actually loaded the intended file.

## Secrets and external editors

Game configuration files may contain readable passwords or tokens because the game requires them. Synix's encrypted settings storage does not encrypt every third-party configuration file.

Avoid sharing complete files publicly. If another editor or the server changes a file while it is open in Synix, reload and compare before saving rather than overwriting newer changes.

For Satisfactory's live API options, use [Satisfactory Control Center](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center); those are distinct from editing its on-disk INI files.
