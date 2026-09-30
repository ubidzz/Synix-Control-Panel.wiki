# Game List

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **GAME CATALOG** · Steam download audit: September 29, 2026

This corrected reference contains **220 game definitions**, following a SteamDB review of all 227 original profiles and their 217 distinct positive Steam AppIDs. Seven unusable Windows installer profiles were removed. Minecraft also offers Bedrock through its edition selector; it is not a second definition row.

**Build status:** the catalog corrections are prepared in the Synix source and require a new build/release. They do not change the already-published v1.0.25 installer. Check your installed build's Game Support Catalog. See the [Steam Download Audit](https://github.com/ubidzz/Synix-Control-Panel/wiki/Steam-Download-Audit) for changes, removals and evidence.

Use **Add Server → Game Support Catalog** for the installed build's capabilities and verification information. Use [Game Mod Support](https://github.com/ubidzz/Synix-Control-Panel/wiki/Game-Mod-Support) for documented mod/plugin methods across the same catalog.

## Definitions are not certifications

A definition describes installation, executable, defaults, configuration, and supported controller behavior. It is not proof that every feature has been tested on every game version or PC.

The bundled verification file contains historical records for **33 games**. By category it has 33 install, 28 start, 29 stop, 28 monitoring, 26 configuration, and 18 argument records. Those records were collected across multiple Synix versions; the file was exported September 9, 2026. This wiki update does not reclassify them as new v1.0.25 live tests.

Local verification results can differ. “Not verified yet” means no applicable recorded result, not necessarily that the game is broken.

## Read the port columns correctly

- These are **Synix template defaults**, not independently certified requirements for every current game version.
- The query column is a stored field. A number does not prove that a compatible query service is listening or that you should forward it.
- **An asterisk (*) means the normal query flag is not enabled in that definition.** Other game-specific monitoring may still exist.
- Steam login indicates whether the profile requests authenticated SteamCMD access. Ownership/account/game requirements can still apply.
- **Download AppID** is the SteamCMD package to install, not necessarily the game's store/client ID. Every positive ID links to its SteamDB depot page.
- **Package selection** identifies a required GoldSrc game selector or Steam branch. A dash uses the default package behavior.
- A dash for Download AppID means the profile uses an official non-Steam server download.
- The real saved configuration, selected edition, and game's official instructions take precedence over copying this table.

Satisfactory's legacy query-field value is not an extra forwarding requirement for the [local API integration](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center). Dune's query field is RMQ deployment metadata; follow the [Dune guide](https://github.com/ubidzz/Synix-Control-Panel/wiki/Dune:-Awakening-Server-Guide).

See [Networking & Port Forwarding](https://github.com/ubidzz/Synix-Control-Panel/wiki/Networking-&-Port-Forwarding) before changing router/firewall settings.

## Why some games share a download ID

Steam packages are not one-to-one with game names. Valve distributes eight GoldSrc servers through [HLDS app 90](https://steamdb.info/app/90/depots/); `app_set_config 90 mod <folder>` selects the game. The Isle's [dedicated-server app 412680](https://steamdb.info/app/412680/depots/) supplies Legacy on `public` and Evrima on `evrima`. Replacing these with retail client IDs would be incorrect.

Terraria (105600) and Stormworks (573090) are documented bundled-server exceptions: their owned game downloads contain `TerrariaServer.exe` and `server64.exe`. Synix launches those dedicated-server executables, not the player client. Both require Steam login/ownership.

## Built-in definitions

| Game | Download AppID | Package selection | Game port | Query field | Steam login requested |
|---|---|---|---|---|---|
| 7 Days to Die | [294420](https://steamdb.info/app/294420/depots/) | — | 26900 | 26900 | No |
| Abiotic Factor | [2857200](https://steamdb.info/app/2857200/depots/) | — | 7777 | 27015 | No |
| Action: Source | [985050](https://steamdb.info/app/985050/depots/) | — | 27015 | 27015 | No |
| Age of Chivalry | [17515](https://steamdb.info/app/17515/depots/) | — | 27015 | 27015 | No |
| Airmen | [680870](https://steamdb.info/app/680870/depots/) | — | 7777 | 27015 * | No |
| Alien Swarm: Reactive Drop | [582400](https://steamdb.info/app/582400/depots/) | — | 27050 | 27050 | No |
| America's Army: Proving Grounds | [203300](https://steamdb.info/app/203300/depots/) | — | 7777 | 27015 | No |
| American Truck Simulator | [2239530](https://steamdb.info/app/2239530/depots/) | — | 27015 | 27016 | No |
| Angels Fall First | [407480](https://steamdb.info/app/407480/depots/) | — | 7777 | 27015 | No |
| Archean | [3557220](https://steamdb.info/app/3557220/depots/) | — | 8881 | 8881 * | No |
| ARK: Survival Ascended | [2430930](https://steamdb.info/app/2430930/depots/) | — | 7777 | 27015 * | No |
| ARK: Survival Evolved | [376030](https://steamdb.info/app/376030/depots/) | — | 7777 | 27015 | No |
| Arma 3 | [233780](https://steamdb.info/app/233780/depots/) | — | 2302 | 2303 | Yes |
| Arma Reforger | [1874900](https://steamdb.info/app/1874900/depots/) | — | 2001 | 17777 | No |
| ASKA | [3246670](https://steamdb.info/app/3246670/depots/) | — | 27015 | 27016 | No |
| Assetto Corsa | [302550](https://steamdb.info/app/302550/depots/) | — | 9600 | 9601 * | Yes |
| Assetto Corsa Competizione | [1430110](https://steamdb.info/app/1430110/depots/) | — | 9000 | 9001 * | No |
| ASTRONEER | [728470](https://steamdb.info/app/728470/depots/) | — | 8777 | 8777 * | No |
| Atlas | [1006030](https://steamdb.info/app/1006030/depots/) | — | 57555 | 57555 | No |
| Automobilista 2 | [1338040](https://steamdb.info/app/1338040/depots/) | — | 27015 | 27016 * | No |
| Avorion | [565060](https://steamdb.info/app/565060/depots/) | — | 27000 | 27003 | No |
| Barotrauma | [1026340](https://steamdb.info/app/1026340/depots/) | — | 27015 | 27016 | No |
| BeamMP | — | — | 30814 | 30814 * | No |
| Beasts of Bermuda | [882430](https://steamdb.info/app/882430/depots/) | — | 7777 | 27015 | No |
| Beyond the Wire | [1064780](https://steamdb.info/app/1064780/depots/) | — | 7787 | 27165 | No |
| Black Mesa | [346680](https://steamdb.info/app/346680/depots/) | — | 27015 | 27015 | No |
| Blackwake | [423410](https://steamdb.info/app/423410/depots/) | — | 27015 | 27016 * | No |
| Blade Symphony | [228780](https://steamdb.info/app/228780/depots/) | — | 27015 | 27015 | No |
| BrainBread 2 | [475370](https://steamdb.info/app/475370/depots/) | — | 27015 | 27015 | No |
| Chivalry: Deadliest Warrior | [258680](https://steamdb.info/app/258680/depots/) | — | 7777 | 7778 | Yes |
| Chivalry: Medieval Warfare | [220070](https://steamdb.info/app/220070/depots/) | — | 7777 | 27015 | No |
| Citadel: Forged with Fire | [489650](https://steamdb.info/app/489650/depots/) | — | 7777 | 27015 | No |
| Codename CURE | [383410](https://steamdb.info/app/383410/depots/) | — | 27015 | 27015 | No |
| Colony Survival | [748090](https://steamdb.info/app/748090/depots/) | — | 27016 | 27016 | No |
| Conan Exiles | [443030](https://steamdb.info/app/443030/depots/) | — | 7777 | 27015 | No |
| Contagion | [293030](https://steamdb.info/app/293030/depots/) | — | 27015 | 27015 | No |
| Core Keeper | [1963720](https://steamdb.info/app/1963720/depots/) | — | 27015 | 27016 | No |
| Counter-Strike 1.6 | [90](https://steamdb.info/app/90/depots/) | `90 mod cstrike` | 27015 | 27015 | No |
| Counter-Strike: Condition Zero | [90](https://steamdb.info/app/90/depots/) | `90 mod czero` | 27015 | 27015 | No |
| Counter-Strike: Source | [232330](https://steamdb.info/app/232330/depots/) | — | 27015 | 27015 | No |
| Craftopia | [1670340](https://steamdb.info/app/1670340/depots/) | — | 6587 | 6587 * | No |
| Creativerse | [1098260](https://steamdb.info/app/1098260/depots/) | — | 27015 | 27016 | No |
| CryoFall | [1061710](https://steamdb.info/app/1061710/depots/) | — | 6000 | 6000 * | No |
| Cubic Odyssey | [3858450](https://steamdb.info/app/3858450/depots/) | — | 27001 | 27002 * | No |
| D.A.T.A | [965690](https://steamdb.info/app/965690/depots/) | — | 7777 | 27105 | No |
| D.I.P.R.I.P. | [17535](https://steamdb.info/app/17535/depots/) | — | 27015 | 27015 | No |
| Dark and Light | [630230](https://steamdb.info/app/630230/depots/) | — | 7777 | 27015 | No |
| Dark Messiah of Might & Magic Dedicated Server | [2145](https://steamdb.info/app/2145/depots/) | — | 27015 | 27015 | Yes |
| Darkest Hour: Europe '44-'45 | [1290](https://steamdb.info/app/1290/depots/) | — | 7757 | 7758 * | Yes |
| Day of Defeat | [90](https://steamdb.info/app/90/depots/) | `90 mod dod` | 27015 | 27015 | No |
| Day of Defeat: Source | [232290](https://steamdb.info/app/232290/depots/) | — | 27015 | 27015 | No |
| Day of Dragons | [1088320](https://steamdb.info/app/1088320/depots/) | — | 7777 | 27015 | No |
| Day of Infamy | [462310](https://steamdb.info/app/462310/depots/) | — | 27015 | 27015 | No |
| Days of War | [541790](https://steamdb.info/app/541790/depots/) | — | 7777 | 27015 | No |
| DayZ | [223350](https://steamdb.info/app/223350/depots/) | — | 2302 | 27016 | Yes |
| Deadlived | [4122590](https://steamdb.info/app/4122590/depots/) | — | 7777 | 27015 * | No |
| DeadPoly | [2208380](https://steamdb.info/app/2208380/depots/) | — | 7777 | 27015 | No |
| Deathmatch Classic | [90](https://steamdb.info/app/90/depots/) | `90 mod dmc` | 27015 | 27015 | No |
| Desynced | [2943070](https://steamdb.info/app/2943070/depots/) | — | 27015 | 27016 | No |
| Dino D-Day | [70010](https://steamdb.info/app/70010/depots/) | — | 27015 | 27015 | Yes |
| Don't Starve Together | [343050](https://steamdb.info/app/343050/depots/) | — | 10999 | 27016 | No |
| Dune: Awakening | [4754530](https://steamdb.info/app/4754530/depots/) | — | 7777 | 31982 * | No |
| Dysterra | [2214780](https://steamdb.info/app/2214780/depots/) | — | 27015 | 27015 | No |
| Dystopia | [17585](https://steamdb.info/app/17585/depots/) | — | 27015 | 27015 | No |
| E.Y.E: Divine Cybermancy | [91720](https://steamdb.info/app/91720/depots/) | — | 27015 | 27015 | Yes |
| Eco | [739590](https://steamdb.info/app/739590/depots/) | — | 3000 | 3001 * | No |
| Eden Star | [419790](https://steamdb.info/app/419790/depots/) | — | 7777 | 27017 | No |
| Empires Mod | [460040](https://steamdb.info/app/460040/depots/) | — | 27015 | 27015 | No |
| Empyrion - Galactic Survival | [530870](https://steamdb.info/app/530870/depots/) | — | 30000 | 30001 | No |
| Enshrouded | [2278520](https://steamdb.info/app/2278520/depots/) | — | 15636 | 15637 | No |
| Eternal Silence | [17555](https://steamdb.info/app/17555/depots/) | — | 27015 | 27015 | No |
| Euro Truck Simulator 2 | [1948160](https://steamdb.info/app/1948160/depots/) | — | 27015 | 27016 | No |
| Evolution Survival | [3810500](https://steamdb.info/app/3810500/depots/) | — | 7777 | 27015 | No |
| Fistful of Frags | [295230](https://steamdb.info/app/295230/depots/) | — | 27015 | 27015 | No |
| Fortress Forever | [329710](https://steamdb.info/app/329710/depots/) | — | 27015 | 27015 | No |
| Foundry | [2915550](https://steamdb.info/app/2915550/depots/) | — | 3724 | 27015 | No |
| Frozen Flame | [1348640](https://steamdb.info/app/1348640/depots/) | — | 7777 | 7778 | No |
| Garry's Mod | [4020](https://steamdb.info/app/4020/depots/) | — | 27015 | 27015 | No |
| Ground Branch | [476400](https://steamdb.info/app/476400/depots/) | — | 7777 | 27015 | No |
| GROUND BRANCH CTE | [1207110](https://steamdb.info/app/1207110/depots/) | — | 7777 | 27015 | No |
| Half-Life 2: Deathmatch | [232370](https://steamdb.info/app/232370/depots/) | — | 27015 | 27015 | No |
| Half-Life Deathmatch: Source | [255470](https://steamdb.info/app/255470/depots/) | — | 27015 | 27015 | No |
| Half-Life Dedicated Server | [90](https://steamdb.info/app/90/depots/) | `90 mod valve` | 27015 | 27015 | No |
| Half-Life: Opposing Force | [90](https://steamdb.info/app/90/depots/) | `90 mod gearbox` | 27015 | 27015 | No |
| Hanako: Honor & Blade | [668390](https://steamdb.info/app/668390/depots/) | — | 7777 | 27015 * | No |
| Heat | [996600](https://steamdb.info/app/996600/depots/) | — | 27015 | 27016 * | No |
| HELL'S NEW WORLD | [1041860](https://steamdb.info/app/1041860/depots/) | — | 7777 | 27015 * | No |
| Hellion | [598850](https://steamdb.info/app/598850/depots/) | — | 27015 | 27016 * | No |
| Holdfast: Nations At War | [1424230](https://steamdb.info/app/1424230/depots/) | — | 20101 | 27015 | No |
| HumanitZ | [2728330](https://steamdb.info/app/2728330/depots/) | — | 7777 | 27015 | No |
| Hurtworld | [405100](https://steamdb.info/app/405100/depots/) | — | 12871 | 12881 | No |
| HYPERCHARGE: Unboxed | [1045940](https://steamdb.info/app/1045940/depots/) | — | 7777 | 27015 | No |
| Icarus | [2089300](https://steamdb.info/app/2089300/depots/) | — | 17777 | 27016 | No |
| Insurgency (2014) | [237410](https://steamdb.info/app/237410/depots/) | — | 27015 | 27015 | No |
| Insurgency Mod | [17705](https://steamdb.info/app/17705/depots/) | — | 27015 | 27015 | No |
| Insurgency: Sandstorm | [581330](https://steamdb.info/app/581330/depots/) | — | 27102 | 27131 | No |
| IOSoccer | [673990](https://steamdb.info/app/673990/depots/) | — | 27015 | 27015 | No |
| Isles of Yore | [1827320](https://steamdb.info/app/1827320/depots/) | — | 7777 | 27015 | No |
| Jabroni Brawl: Episode 3 | [869800](https://steamdb.info/app/869800/depots/) | — | 27015 | 27015 | No |
| JBMod | [2181210](https://steamdb.info/app/2181210/depots/) | — | 27015 | 27015 | No |
| Just Cause 2: Multiplayer | [261140](https://steamdb.info/app/261140/depots/) | — | 7777 | 7777 * | No |
| Just Cause 3 Multiplayer | [619960](https://steamdb.info/app/619960/depots/) | — | 4200 | 4203 | No |
| Killing Floor | [215350](https://steamdb.info/app/215350/depots/) | — | 7707 | 7708 * | Yes |
| Killing Floor 2 | [232130](https://steamdb.info/app/232130/depots/) | — | 7777 | 27015 | No |
| Last Oasis | [920720](https://steamdb.info/app/920720/depots/) | — | 7777 | 27015 | No |
| Left 4 Dead (1) | [222840](https://steamdb.info/app/222840/depots/) | — | 27015 | 27015 | No |
| Left 4 Dead 2 | [222860](https://steamdb.info/app/222860/depots/) | — | 27015 | 27015 | No |
| Life is Feudal: Your Own | [320850](https://steamdb.info/app/320850/depots/) | — | 28000 | 28001 * | No |
| Logic World | [1252670](https://steamdb.info/app/1252670/depots/) | — | 43531 | 43531 * | No |
| Longvinter | [1639880](https://steamdb.info/app/1639880/depots/) | — | 7777 | 27016 * | No |
| Mainland | [3392870](https://steamdb.info/app/3392870/depots/) | — | 7777 | 27015 | No |
| Medieval Engineers | [367970](https://steamdb.info/app/367970/depots/) | — | 27015 | 27016 | No |
| Memories of Mars | [897590](https://steamdb.info/app/897590/depots/) | — | 7777 | 27015 | No |
| Military Conflict: Vietnam | [1136190](https://steamdb.info/app/1136190/depots/) | — | 27015 | 27015 | No |
| Minecraft | — | — | 25565 | 25565 * | No |
| Miscreated | [302200](https://steamdb.info/app/302200/depots/) | — | 64090 | 64091 * | No |
| Modular Combat | [366360](https://steamdb.info/app/366360/depots/) | — | 27015 | 27015 | No |
| Monday Night Combat | [63220](https://steamdb.info/app/63220/depots/) | — | 7777 | 27015 | Yes |
| Mordhau | [629800](https://steamdb.info/app/629800/depots/) | — | 7777 | 27015 | No |
| Mount & Blade II: Bannerlord | [1863440](https://steamdb.info/app/1863440/depots/) | — | 7230 | 7230 * | No |
| Myth of Empires | [1794810](https://steamdb.info/app/1794810/depots/) | — | 7777 | 27015 | No |
| nanos world | [1936830](https://steamdb.info/app/1936830/depots/) | — | 7777 | 7778 | No |
| Natural Selection 2 | [4940](https://steamdb.info/app/4940/depots/) | — | 27015 | 27016 | No |
| Necesse | [1169370](https://steamdb.info/app/1169370/depots/) | — | 14159 | 14159 * | No |
| NEOTOKYO | [313600](https://steamdb.info/app/313600/depots/) | — | 27015 | 27015 | No |
| Night of the Dead | [1420710](https://steamdb.info/app/1420710/depots/) | — | 7777 | 27015 * | No |
| Nightingale | [3796810](https://steamdb.info/app/3796810/depots/) | — | 7777 | 27015 * | No |
| No More Room in Hell | [317670](https://steamdb.info/app/317670/depots/) | — | 27015 | 27015 | No |
| No One Survived | [2329680](https://steamdb.info/app/2329680/depots/) | — | 7777 | 27015 | No |
| NS2: Combat | [313900](https://steamdb.info/app/313900/depots/) | — | 27015 | 27016 | No |
| Nuclear Dawn | [111710](https://steamdb.info/app/111710/depots/) | — | 27015 | 27015 | No |
| Nuclear Option | [3930080](https://steamdb.info/app/3930080/depots/) | — | 7777 | 7778 * | No |
| Onset | [1204170](https://steamdb.info/app/1204170/depots/) | — | 7777 | 7776 | No |
| Operation: Harsh Doorstop | [950900](https://steamdb.info/app/950900/depots/) | — | 7777 | 27015 | No |
| Out of Reach | [406800](https://steamdb.info/app/406800/depots/) | — | 27015 | 27016 * | No |
| Outlaws of the Old West | [915070](https://steamdb.info/app/915070/depots/) | — | 7777 | 27015 | No |
| Painkiller: Hell & Damnation | [230030](https://steamdb.info/app/230030/depots/) | — | 7777 | 27015 * | Yes |
| Palworld | [2394010](https://steamdb.info/app/2394010/depots/) | — | 8211 | 8212 * | No |
| Pirates, Vikings, and Knights II | [17575](https://steamdb.info/app/17575/depots/) | — | 27015 | 27015 | No |
| PixARK | [824360](https://steamdb.info/app/824360/depots/) | — | 7777 | 27015 | No |
| Plains of Pain | [2227360](https://steamdb.info/app/2227360/depots/) | — | 7777 | 7777 * | No |
| PlayerVs | [1023620](https://steamdb.info/app/1023620/depots/) | — | 7777 | 27015 * | No |
| Primal Carnage: Extinction | [336400](https://steamdb.info/app/336400/depots/) | — | 7777 | 27015 | No |
| Project CARS | [332670](https://steamdb.info/app/332670/depots/) | — | 27015 | 27016 | No |
| Project CARS 2 | [413770](https://steamdb.info/app/413770/depots/) | — | 27015 | 27016 | Yes |
| Project Zomboid | [380870](https://steamdb.info/app/380870/depots/) | — | 16261 | 16262 | No |
| Puck | [3481440](https://steamdb.info/app/3481440/depots/) | — | 7777 | 27015 * | No |
| QANGA | [1652070](https://steamdb.info/app/1652070/depots/) | — | 10000 | 27016 | No |
| RaceRoom | [354060](https://steamdb.info/app/354060/depots/) | — | 60000 | 60002 * | No |
| Re.Poly | [1189160](https://steamdb.info/app/1189160/depots/) | — | 7777 | 27015 | No |
| Red Orchestra 2: Heroes of Stalingrad | [212542](https://steamdb.info/app/212542/depots/) | — | 7777 | 27015 | Yes |
| Reflex Arena | [329740](https://steamdb.info/app/329740/depots/) | — | 25787 | 25797 | No |
| Reign of Kings | [381690](https://steamdb.info/app/381690/depots/) | — | 7350 | 7350 * | No |
| Return to Moria | [3349480](https://steamdb.info/app/3349480/depots/) | — | 7777 | 27015 * | No |
| rFactor 2 | [400300](https://steamdb.info/app/400300/depots/) | — | 54297 | 54297 | No |
| Ricochet | [90](https://steamdb.info/app/90/depots/) | `90 mod ricochet` | 27015 | 27015 | No |
| Right to Rule | [1003980](https://steamdb.info/app/1003980/depots/) | — | 7777 | 27015 * | No |
| Rising Storm 2: Vietnam | [418480](https://steamdb.info/app/418480/depots/) | — | 7777 | 27015 | No |
| Rising World | [339010](https://steamdb.info/app/339010/depots/) | — | 4255 | 4255 | No |
| RuneScape: Dragonwilds | [4019830](https://steamdb.info/app/4019830/depots/) | — | 7777 | 7777 * | No |
| Rust | [258550](https://steamdb.info/app/258550/depots/) | — | 7777 | 28015 | No |
| s&box | [1892930](https://steamdb.info/app/1892930/depots/) | — | 27015 | 27016 | No |
| Saleblazers | [3099600](https://steamdb.info/app/3099600/depots/) | — | 7777 | 27015 * | No |
| Sapiens | [2886350](https://steamdb.info/app/2886350/depots/) | — | 16161 | 16162 * | No |
| Satisfactory | [1690800](https://steamdb.info/app/1690800/depots/) | — | 7777 | 15777 * | No |
| SCP: 5K | [884110](https://steamdb.info/app/884110/depots/) | — | 7777 | 27015 | No |
| SCP: Secret Laboratory | [996560](https://steamdb.info/app/996560/depots/) | — | 7777 | 7777 * | No |
| SCUM | [3792580](https://steamdb.info/app/3792580/depots/) | — | 7042 | 7043 | No |
| Serious Sam 2017 | [564390](https://steamdb.info/app/564390/depots/) | — | 27015 | 27015 * | No |
| Serious Sam 3: BFE | [41080](https://steamdb.info/app/41080/depots/) | — | 27015 | 27016 * | No |
| Serious Sam Classics: Revolution | [299310](https://steamdb.info/app/299310/depots/) | — | 27015 | 27015 * | No |
| Serious Sam HD: The First Encounter | [41005](https://steamdb.info/app/41005/depots/) | — | 27015 | 27016 * | Yes |
| Serious Sam HD: The Second Encounter | [41015](https://steamdb.info/app/41015/depots/) | — | 27015 | 27016 * | No |
| Ships At Sea | [3951240](https://steamdb.info/app/3951240/depots/) | — | 7777 | 15000 * | No |
| Silica | [2738040](https://steamdb.info/app/2738040/depots/) | — | 26900 | 26901 * | No |
| Smalland: Survive the Wilds | [808040](https://steamdb.info/app/808040/depots/) | — | 7777 | 27015 * | No |
| Sniper Elite 4 | [568880](https://steamdb.info/app/568880/depots/) | — | 27005 | 27010 | No |
| Soldat | [638500](https://steamdb.info/app/638500/depots/) | — | 23073 | 23073 * | No |
| Sons Of The Forest | [2465200](https://steamdb.info/app/2465200/depots/) | — | 8766 | 27016 | No |
| Soulmask | [3017310](https://steamdb.info/app/3017310/depots/) | — | 8777 | 27016 | No |
| Space Engineers | [298740](https://steamdb.info/app/298740/depots/) | — | 27016 | 27016 | No |
| Squad | [403240](https://steamdb.info/app/403240/depots/) | — | 7787 | 27165 * | No |
| Squad 44 (Post Scriptum) | [746200](https://steamdb.info/app/746200/depots/) | — | 7787 | 27165 | No |
| Starground | [3754950](https://steamdb.info/app/3754950/depots/) | — | 7777 | 27015 * | No |
| StarRupture | [3809400](https://steamdb.info/app/3809400/depots/) | — | 7777 | 27015 * | No |
| Stationeers | [600760](https://steamdb.info/app/600760/depots/) | — | 27016 | 27015 * | No |
| Stormworks: Build and Rescue | [573090](https://steamdb.info/app/573090/depots/) | Bundled dedicated server | 25564 | 25564 * | Yes |
| Subsistence | [1362640](https://steamdb.info/app/1362640/depots/) | — | 7777 | 27015 * | No |
| Sunkenland | [2667530](https://steamdb.info/app/2667530/depots/) | — | 27015 | 27015 * | No |
| Survive the Nights | [1502300](https://steamdb.info/app/1502300/depots/) | — | 7950 | 7950 | No |
| Sven Co-op | [276060](https://steamdb.info/app/276060/depots/) | — | 27015 | 27015 | No |
| Synergy | [17525](https://steamdb.info/app/17525/depots/) | — | 27015 | 27015 | No |
| Takedown: Red Sabre | [261020](https://steamdb.info/app/261020/depots/) | — | 7777 | 27015 | Yes |
| Team Fortress 2 | [232250](https://steamdb.info/app/232250/depots/) | — | 27015 | 27015 | No |
| Team Fortress 2 Classified | [3557020](https://steamdb.info/app/3557020/depots/) | — | 27015 | 27015 | No |
| Team Fortress 2: Gold Rush | [4007540](https://steamdb.info/app/4007540/depots/) | — | 27015 | 27015 | No |
| Team Fortress 2008 | [955080](https://steamdb.info/app/955080/depots/) | — | 27015 | 27015 | No |
| Team Fortress Classic | [90](https://steamdb.info/app/90/depots/) | `90 mod tfc` | 27015 | 27015 | No |
| Terraria | [105600](https://steamdb.info/app/105600/depots/) | Bundled dedicated server | 7777 | 7777 * | Yes |
| The Forest | [556450](https://steamdb.info/app/556450/depots/) | — | 27015 | 27016 | No |
| The Front | [2612550](https://steamdb.info/app/2612550/depots/) | — | 7777 | 27015 | No |
| The Haunted: Hell's Reach | [43210](https://steamdb.info/app/43210/depots/) | — | 7777 | 27015 * | Yes |
| The Isle | [412680](https://steamdb.info/app/412680/depots/) | `-beta public` | 7777 | 27015 | No |
| The Isle (Evrima) | [412680](https://steamdb.info/app/412680/depots/) | `-beta evrima` | 7777 | 27015 * | No |
| The Riftbreaker | [4114030](https://steamdb.info/app/4114030/depots/) | — | 6321 | 6321 * | No |
| Tower Unite | [439660](https://steamdb.info/app/439660/depots/) | — | 7777 | 27016 | No |
| Treason | [1875500](https://steamdb.info/app/1875500/depots/) | — | 27015 | 27015 | No |
| Undoing | [805210](https://steamdb.info/app/805210/depots/) | — | 7777 | 27015 * | No |
| Unturned | [1110390](https://steamdb.info/app/1110390/depots/) | — | 27015 | 27016 | No |
| V Rising | [1829350](https://steamdb.info/app/1829350/depots/) | — | 9876 | 9877 | No |
| Valheim | [896660](https://steamdb.info/app/896660/depots/) | — | 2456 | 2457 | No |
| VEIN | [2131400](https://steamdb.info/app/2131400/depots/) | — | 7777 | 7778 | No |
| Warfork | [1136510](https://steamdb.info/app/1136510/depots/) | — | 44400 | 44400 * | No |
| Wickland | [332510](https://steamdb.info/app/332510/depots/) | — | 7778 | 7778 * | No |
| Windrose | [4129620](https://steamdb.info/app/4129620/depots/) | — | 7777 | 27015 * | No |
| Wreckfest | [361580](https://steamdb.info/app/361580/depots/) | — | 27015 | 27016 * | No |
| Wreckfest 2 | [3519390](https://steamdb.info/app/3519390/depots/) | — | 30100 | 27015 * | No |
| Wurm Unlimited | [402370](https://steamdb.info/app/402370/depots/) | — | 3724 | 27016 | No |
| Zero World | [2070070](https://steamdb.info/app/2070070/depots/) | — | 7777 | 27015 * | No |
| Zombie Panic! Source | [17505](https://steamdb.info/app/17505/depots/) | — | 27015 | 27015 | No |

## Sources and corrections

[Definition library](https://github.com/ubidzz/Synix-Control-Panel/tree/v1.0.25/SynixApp/Database/GameDefinitions) · [Bundled verification records and dates](https://github.com/ubidzz/Synix-Control-Panel/blob/v1.0.25/SynixApp/Database/GameDefinitions/game-verification.json)

Report the game/version, affected operation, redacted error, and authoritative dedicated-server reference through [GitHub Issues](https://github.com/ubidzz/Synix-Control-Panel/issues). Do not include credentials or private server files.

See [Development & Game Definitions](https://github.com/ubidzz/Synix-Control-Panel/wiki/Development-and-Game-Definitions) for contribution and verification rules.
