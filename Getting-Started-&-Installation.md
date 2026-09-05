# Getting Started & Installation

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **GET STARTED** · v1.0.24

---

This guide covers official Synix v1.0.24 Windows x64 packages. The .NET 10 runtime is included; installing a separate .NET runtime is not required for these release packages. Game servers may have additional requirements.

## Install Synix

Choose one method. You do not need to install all three.

### WinGet

Open a normal, non-administrator PowerShell or Command Prompt window:

```powershell
winget install --exact --id ubidzz.Synix
```

To check the installed version:

```powershell
winget list --exact --id ubidzz.Synix
```

To upgrade when a newer package is available:

```powershell
winget upgrade --exact --id ubidzz.Synix
```

The exact identifier avoids selecting a similarly named package. See Microsoft's [WinGet install documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/install) for command options. Do not bypass installer-hash failures; investigate or report them.

### Windows installer

Download **SynixSetup.msi** from [official releases](https://github.com/ubidzz/Synix-Control-Panel/releases/latest), then open it.

The MSI installs for the current Windows user under `%LocalAppData%\Programs\Synix`, creates shortcuts, and registers the application in Windows' installed-apps list. Use the normal installer workflow; running the whole application as administrator is not required.

### Standalone application

Download **Synix.Control.Panel.exe** from the same official release page and run it from a folder you can write to.

The executable is standalone, but your game servers and Synix data are stored separately. Moving or deleting the executable does not move or erase those files.

## Upgrading from older releases

If you installed **v1.0.20 or earlier using SynixSetup.exe**, uninstall that older application first, then install the MSI. The [v1.0.24 release guidance](https://github.com/ubidzz/Synix-Control-Panel/releases/tag/v1.0.24) explains the installer change. Keep a verified backup before an upgrade.

An application upgrade and a game-server update are different operations. Synix's update control updates Synix; the selected server's update actions update that game.

Stop servers and finish active downloads, backups, and transfers before maintenance on the control panel. Do not replace an executable that is still running.

## Create your first server

1. Open Synix and allow its SteamCMD dependency check to finish.
2. Choose **Add Server**, then the option to create a new server.
3. In **General**, enter a unique server name and select the game. Choose an edition, game version, or loader where offered.
4. Review the enabled settings for security, world generation, networking, automation, and installation.
5. Resolve the specific required-setting messages. The setup strip guides you through **Server details → Required settings → Review → Save server**; reviewing is optional and does not add another save requirement.
6. Choose **Save Server**, select the new dashboard entry, and choose **Start**.
7. Follow first-start guidance and watch **Activity & Diagnostics** while Synix installs or prepares the server.
8. Finish any game-owned setup, then test joining locally before inviting outside players.

There is no separate SteamCMD tab you must visit to download every new server. The selected server's workflow handles supported installation steps. Saving an entry alone does not mean its game has finished installing.

See [Server Readiness & First Start](https://github.com/ubidzz/Synix-Control-Panel/wiki/Server-Readiness-and-First-Start), [Minecraft](https://github.com/ubidzz/Synix-Control-Panel/wiki/Minecraft-Server-Guide), or [Satisfactory](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center) for the next steps.

## Where files are stored

| Location | Purpose |
|---|---|
| `%LocalAppData%\Programs\Synix` | MSI-installed application files |
| `C:\Synix` | Main Synix data and server workspace |
| `C:\Synix\SteamCMD` | Shared SteamCMD installation |
| `C:\Synix\Games\<game>\<server>` | Default game-server installation folders |
| `C:\Synix\BackupGames` | Default backup root; use Open Backup Folder to find the selected server's archives |
| `C:\Synix\SynixData\logs` | Synix text logs and crash diagnostics |

Names may be sanitized for Windows paths. Custom install and backup locations can be on other drives. Some games also store saves outside their installation folder; check the game's own documentation and the [backup coverage notes](https://github.com/ubidzz/Synix-Control-Panel/wiki/Backups-Restore-and-Transfers).

Synix also uses normal Windows per-user settings and supporting files. It is not accurate to say that nothing is ever written to AppData or the registry.

A server identity helps organize entries and paths; it is **not a security container or virtual machine**. Two servers still need separate writable folders and non-conflicting ports.

## Uninstall without losing your servers

For an MSI or WinGet installation, use Windows **Settings → Apps**, or:

```powershell
winget uninstall --exact --id ubidzz.Synix
```

For the standalone version, close Synix and remove only the executable if you no longer need it.

> **Do not delete C:\Synix as an uninstall step.** It can contain your server worlds, configurations, saved connections, and backups. Keep custom server folders too. Delete server data only as a separate, deliberate decision after verifying your backups.

## Windows security warnings

WinGet availability does not mean the installer is code-signed or that Windows will never warn. See [Troubleshooting & FAQs](https://github.com/ubidzz/Synix-Control-Panel/wiki/Troubleshooting-&-FAQs) for the difference between SmartScreen, Smart App Control, and an antivirus detection.
