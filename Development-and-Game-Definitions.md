# Development & Game Definitions

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **DEVELOPMENT** · v1.0.24

---

This page is for contributors and advanced users. You do not need developer tools to install or manage normal servers.

Synix is a C#/.NET 10 Windows Forms application with built-in game definitions. Source availability does not remove the project's [license restrictions](https://github.com/ubidzz/Synix-Control-Panel/blob/master/LICENSE.md); read them before redistributing code or builds.

## Source layout

Within `SynixApp`:

| Folder | Responsibility |
|---|---|
| `UI` | Feature-oriented windows for Dashboard, ServerSetup, Settings, Diagnostics, ServerManagement, Transfers, Discord, GameDefinitions, Help, Onboarding, and Updates |
| `ServerHandler` | Game/lifecycle controllers, Minecraft, Satisfactory, configuration handling, and related server integrations |
| `SynixEngine` | Application coordination, lifecycle, maintenance, networking, backups, transfers, security, diagnostics, and other feature groups |
| `Design` | Shared controls, layout, menus, themes, and window helpers |
| `Database/GameDefinitions` | Per-game JSON definitions and configuration templates |
| `Database/ModSystems` | Built-in add-on-system definitions |
| `Localization` | English, French, German, and Spanish interface catalogs and generators |
| `Tests` | Tests organized by feature |

Use the repository's project/solution files and .NET 10 SDK when building from source. The SDK is a development requirement; official application downloads already include their runtime.

## Adding or correcting a game profile

Start with the [Game Definition Library instructions](https://github.com/ubidzz/Synix-Control-Panel/blob/v1.0.24/SynixApp/Database/GameDefinitions/README.md).

A definition supplies supported executable and download information, Steam AppID/login requirements, arguments, ports, configuration behavior, runtime prerequisites, and controller capabilities.

- Use official dedicated-server documentation and real generated configuration files.
- Keep paths relative to the server root where required.
- Include every supported complete configuration template with the correct installed location.
- Keep machine-facing identifiers, arguments, and configuration values exact.
- Increment the appropriate definition/configuration/template revisions for changes.
- Validate the library, build, and run the relevant tests.
- Test install, start, stop, and monitoring with the actual game before recording verification.

The Definition Builder is a **development-build tool**. Dropping an arbitrary JSON file into a user's installed Synix folder does not add a new game to the compiled release.

Definitions select approved built-in behavior; they cannot dynamically load arbitrary handlers, assemblies, or downloaded scripts.

## Add-on definitions

Read the [Mod-system library](https://github.com/ubidzz/Synix-Control-Panel/tree/v1.0.24/SynixApp/Database/ModSystems). Document whether a workflow installs local files, manages provider IDs, or only detects content.

Do not describe external catalog links as automatic package/dependency installation.

## Translations

Follow the [localization instructions](https://github.com/ubidzz/Synix-Control-Panel/blob/v1.0.24/SynixApp/Localization/README.md).

Update the neutral English resources and supported translated catalogs together. Preserve format placeholders. Translate user-facing labels and explanations, not game commands, config keys, tokens, file paths, or output-recognition markers.

Help and technical text-log/support-report contents intentionally remain English.

## Testing and release documentation

Choose tests for the affected feature and run the release-readiness checks appropriate to the change. Do not substitute a successful build or MSI install for a real game lifecycle test.

Before publishing a release:

- Verify the published version, installer identity, runtime packaging, and official download links.
- Verify package hashes and installation/upgrade behavior.
- Exercise affected server workflows and failure/recovery paths.
- Update the wiki pages that explain changed user-visible behavior.
- Never include real tokens, credentials, or private test logs in fixtures, issues, or documentation.

Report corrections through [GitHub Issues](https://github.com/ubidzz/Synix-Control-Panel/issues), including official references and redacted reproduction steps.
