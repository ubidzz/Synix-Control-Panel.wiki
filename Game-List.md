# Game List

[← All guides](https://github.com/ubidzz/Synix-Control-Panel/wiki/Home) · **GAME CATALOG** · v1.0.24

---

This table is generated from the **227 built-in game-definition files** in the v1.0.24 source reviewed on September 5, 2026. Minecraft also offers a **Bedrock edition selection** within its setup workflow; it is not a second definition row here.

Use **Add Server → Game Support Catalog** to inspect the installed build's capabilities and local verification results. Definitions can change in later versions.

## Read this before using the port numbers

- These are **Synix template defaults**, not independently certified requirements for every current game version.
- The query column shows the stored query-field value. A number does not prove that a compatible query service exists or that the port must be forwarded.
- **An asterisk (*) means the definition does not enable the normal query flag.** Other game-specific monitoring may still exist.
- Steam login says whether the profile requests authenticated SteamCMD access. Account ownership, availability, and other game requirements can still apply.
- A dash in Steam AppID means the profile does not use a Steam AppID for this installation workflow.
- A listed game is not a promise that all install/start/stop/monitoring operations have been tested on every PC.

For example, Satisfactory's legacy query-field default is not a reason to open an extra port for Synix's [local API integration](https://github.com/ubidzz/Synix-Control-Panel/wiki/Satisfactory-Control-Center). Dune's query-field value is its RMQ deployment port; follow the [Dune guide](https://github.com/ubidzz/Synix-Control-Panel/wiki/Dune:-Awakening-Server-Guide).

See [Networking & Port Forwarding](https://github.com/ubidzz/Synix-Control-Panel/wiki/Networking-&-Port-Forwarding) before changing firewall or router settings.

## Built-in definitions

| Game | Steam AppID | Game port default | Query field default | Profile requests Steam login |
|---|---|---|---|---|
| 7 Days to Die | 294420 | 26900 | 26900 | No |
| Abiotic Factor | 2857200 | 7777 | 27015 | No |
| Action: Source | 985050 | 27015 | 27015 | No |
| Age of Chivalry | 17515 | 27015 | 27015 | No |
| Airmen | 680870 | 7777 | 27015 * | No |
| Alien Swarm: Reactive Drop | 582400 | 27050 | 27050 | No |
| America's Army: Proving Grounds | 203300 | 7777 | 27015 | No |
| American Truck Simulator | 2239530 | 27015 | 27016 | No |
| Angels Fall First | 407480 | 7777 | 27015 | No |
| Archean | 3557220 | 8881 | 8881 * | No |
| ARK: Survival Ascended | 2430930 | 7777 | 27015 * | No |
| ARK: Survival Evolved | 376030 | 7777 | 27015 | No |
| Arma 3 | 233780 | 2302 | 2303 | Yes |
| Arma Reforger | 1874900 | 2001 | 17777 | No |
| ASKA | 3246670 | 27015 | 27016 | No |
| Assetto Corsa | 302550 | 9600 | 9601 * | Yes |
| Assetto Corsa Competizione | 1430110 | 9000 | 9001 * | No |
| ASTRONEER | 728470 | 8777 | 8777 * | No |
| Atlas | 1006030 | 57555 | 57555 | No |
| Automobilista 2 | 1338040 | 27015 | 27016 * | No |
| Avorion | 565060 | 27000 | 27003 | No |
| Barotrauma | 1026340 | 27015 | 27016 | No |
| Battle Splash 2.0 | 761080 | 7777 | 27015 * | No |
| BattleBit Remastered | 689410 | 30000 | 30001 | No |
| BeamMP | — | 30814 | 30814 * | No |
| Beasts of Bermuda | 882430 | 7777 | 27015 | No |
| Beyond the Wire | 1064780 | 7787 | 27165 | No |
| Black Mesa | 346680 | 27015 | 27015 | No |
| Blackwake | 423410 | 27015 | 27016 * | No |
| Blade Symphony | 228780 | 27015 | 27015 | No |
| BrainBread 2 | 475370 | 27015 | 27015 | No |
| Chivalry: Deadliest Warrior | 258680 | 7777 | 7778 | Yes |
| Chivalry: Medieval Warfare | 220070 | 7777 | 27015 | No |
| Citadel: Forged with Fire | 489650 | 7777 | 27015 | No |
| Codename CURE | 383410 | 27015 | 27015 | No |
| Colony Survival | 748090 | 27016 | 27016 | No |
| Conan Exiles | 443030 | 7777 | 27015 | No |
| Contagion | 293030 | 27015 | 27015 | No |
| Core Keeper | 1963720 | 27015 | 27016 | No |
| Counter-Strike 1.6 | 90 | 27015 | 27015 | No |
| Counter-Strike: Condition Zero | 90 | 27015 | 27015 | No |
| Counter-Strike: Source | 232330 | 27015 | 27015 | No |
| Craftopia | 1670340 | 6587 | 6587 * | No |
| Creativerse | 1098260 | 27015 | 27016 | No |
| CryoFall | 1061710 | 6000 | 6000 * | No |
| Cubic Odyssey | 3858450 | 27001 | 27002 * | No |
| D.A.T.A | 965690 | 7777 | 27105 | No |
| D.I.P.R.I.P. | 17535 | 27015 | 27015 | No |
| Dark and Light | 630230 | 7777 | 27015 | No |
| Dark Messiah of Might & Magic Dedicated Server | 2145 | 27015 | 27015 | Yes |
| Darkest Hour: Europe '44-'45 | 1290 | 7757 | 7758 * | Yes |
| Day of Defeat | 90 | 27015 | 27015 | No |
| Day of Defeat: Source | 232290 | 27015 | 27015 | No |
| Day of Dragons | 1088320 | 7777 | 27015 | No |
| Day of Infamy | 462310 | 27015 | 27015 | No |
| Days of War | 541790 | 7777 | 27015 | No |
| DayZ | 223350 | 2302 | 27016 | Yes |
| Deadlived | 4122590 | 7777 | 27015 * | No |
| DeadPoly | 2208380 | 7777 | 27015 | No |
| Deadside | 1275530 | 7777 | 27015 | No |
| Deathmatch Classic | 90 | 27015 | 27015 | No |
| Desynced | 2943070 | 27015 | 27016 | No |
| Dino D-Day | 70010 | 27015 | 27015 | Yes |
| Don't Starve Together | 343050 | 10999 | 27016 | No |
| DUCKSIDE | 2690320 | 7777 | 27015 * | No |
| Dune: Awakening | 4754530 | 7777 | 31982 * | No |
| Dysterra | 2214780 | 27015 | 27015 | No |
| Dystopia | 17585 | 27015 | 27015 | No |
| E.Y.E: Divine Cybermancy | 91720 | 27015 | 27015 | Yes |
| Eco | 739590 | 3000 | 3001 * | No |
| Eden Star | 419790 | 7777 | 27017 | No |
| Empires Mod | 460040 | 27015 | 27015 | No |
| Empyrion - Galactic Survival | 530870 | 30000 | 30001 | No |
| Enshrouded | 2278520 | 15636 | 15637 | No |
| Eternal Silence | 17555 | 27015 | 27015 | No |
| Euro Truck Simulator 2 | 1948160 | 27015 | 27016 | No |
| Evolution Survival | 3810500 | 7777 | 27015 | No |
| Fistful of Frags | 295230 | 27015 | 27015 | No |
| Fortress Forever | 329710 | 27015 | 27015 | No |
| Foundry | 2915550 | 3724 | 27015 | No |
| Frozen Flame | 1348640 | 7777 | 7778 | No |
| Garry's Mod | 4020 | 27015 | 27015 | No |
| Ground Branch | 476400 | 7777 | 27015 | No |
| GROUND BRANCH CTE | 1207110 | 7777 | 27015 | No |
| Half-Life 2: Deathmatch | 232370 | 27015 | 27015 | No |
| Half-Life Deathmatch: Source | 255470 | 27015 | 27015 | No |
| Half-Life Dedicated Server | 90 | 27015 | 27015 | No |
| Half-Life: Opposing Force | 90 | 27015 | 27015 | No |
| Hanako: Honor & Blade | 668390 | 7777 | 27015 * | No |
| Heat | 996600 | 27015 | 27016 * | No |
| HELL'S NEW WORLD | 1041860 | 7777 | 27015 * | No |
| Hellion | 598850 | 27015 | 27016 * | No |
| Holdfast: Nations At War | 1424230 | 20101 | 27015 | No |
| HumanitZ | 2728330 | 7777 | 27015 | No |
| Hurtworld | 405100 | 12871 | 12881 | No |
| HYPERCHARGE: Unboxed | 1045940 | 7777 | 27015 | No |
| Icarus | 2089300 | 17777 | 27016 | No |
| Insurgency (2014) | 237410 | 27015 | 27015 | No |
| Insurgency Mod | 17705 | 27015 | 27015 | No |
| Insurgency: Sandstorm | 581330 | 27102 | 27131 | No |
| IOSoccer | 673990 | 27015 | 27015 | No |
| Isles of Yore | 1827320 | 7777 | 27015 | No |
| Jabroni Brawl: Episode 3 | 869800 | 27015 | 27015 | No |
| JBMod | 2181210 | 27015 | 27015 | No |
| Just Cause 2: Multiplayer | 261140 | 7777 | 7777 * | No |
| Just Cause 3 Multiplayer | 619960 | 4200 | 4203 | No |
| Killing Floor | 215350 | 7707 | 7708 * | Yes |
| Killing Floor 2 | 232130 | 7777 | 27015 | No |
| Last Oasis | 920720 | 7777 | 27015 | No |
| Left 4 Dead (1) | 222840 | 27015 | 27015 | No |
| Left 4 Dead 2 | 222860 | 27015 | 27015 | No |
| Life is Feudal: Your Own | 320850 | 28000 | 28001 * | No |
| Logic World | 1252670 | 43531 | 43531 * | No |
| Longvinter | 1639880 | 7777 | 27016 * | No |
| Mainland | 3392870 | 7777 | 27015 | No |
| Medieval Engineers | 367970 | 27015 | 27016 | No |
| Memories of Mars | 897590 | 7777 | 27015 | No |
| Military Conflict: Vietnam | 1136190 | 27015 | 27015 | No |
| Minecraft | — | 25565 | 25565 * | No |
| Miscreated | 302200 | 64090 | 64091 * | No |
| Modular Combat | 366360 | 27015 | 27015 | No |
| Monday Night Combat | 63220 | 7777 | 27015 | Yes |
| Mordhau | 629800 | 7777 | 27015 | No |
| Mount & Blade II: Bannerlord | 1863440 | 7230 | 7230 * | No |
| Myth of Empires | 1794810 | 7777 | 27015 | No |
| nanos world | 1936830 | 7777 | 7778 | No |
| Natural Selection 2 | 4940 | 27015 | 27016 | No |
| Necesse | 1169370 | 14159 | 14159 * | No |
| NEOTOKYO | 313600 | 27015 | 27015 | No |
| Night of the Dead | 1420710 | 7777 | 27015 * | No |
| Nightingale | 3796810 | 7777 | 27015 * | No |
| No More Room in Hell | 317670 | 27015 | 27015 | No |
| No One Survived | 2329680 | 7777 | 27015 | No |
| NS2: Combat | 313900 | 27015 | 27016 | No |
| Nuclear Dawn | 111710 | 27015 | 27015 | No |
| Nuclear Option | 3930080 | 7777 | 7778 * | No |
| Onset | 1204170 | 7777 | 7776 | No |
| Operation: Harsh Doorstop | 950900 | 7777 | 27015 | No |
| Out of Reach | 406800 | 27015 | 27016 * | No |
| Outlaws of the Old West | 915070 | 7777 | 27015 | No |
| Painkiller: Hell & Damnation | 230030 | 7777 | 27015 * | Yes |
| Palworld | 2394010 | 8211 | 8212 * | No |
| Pavlov VR | 622970 | 7777 | 27015 | No |
| Pirates, Vikings, and Knights II | 17575 | 27015 | 27015 | No |
| PixARK | 824360 | 7777 | 27015 | No |
| Plains of Pain | 2227360 | 7777 | 7777 * | No |
| PlayerVs | 1023620 | 7777 | 27015 * | No |
| Primal Carnage: Extinction | 336400 | 7777 | 27015 | No |
| Project CARS | 332670 | 27015 | 27016 | No |
| Project CARS 2 | 413770 | 27015 | 27016 | Yes |
| Project Zomboid | 380870 | 16261 | 16262 | No |
| Puck | 3481440 | 7777 | 27015 * | No |
| QANGA | 1652070 | 10000 | 27016 | No |
| Quake Live | 349090 | 27960 | 27960 | No |
| RaceRoom | 354060 | 60000 | 60002 * | No |
| Re.Poly | 1189160 | 7777 | 27015 | No |
| Red Orchestra 2: Heroes of Stalingrad | 212542 | 7777 | 27015 | Yes |
| Reflex Arena | 329740 | 25787 | 25797 | No |
| Reign of Kings | 381690 | 7350 | 7350 * | No |
| Return to Moria | 3349480 | 7777 | 27015 * | No |
| rFactor 2 | 400300 | 54297 | 54297 | No |
| Ricochet | 90 | 27015 | 27015 | No |
| Right to Rule | 1003980 | 7777 | 27015 * | No |
| Rising Storm 2: Vietnam | 418480 | 7777 | 27015 | No |
| Rising World | 339010 | 4255 | 4255 | No |
| Risk of Rain 2 | 1180760 | 27015 | 27015 | No |
| RuneScape: Dragonwilds | 4019830 | 7777 | 7777 * | No |
| Rust | 258550 | 7777 | 28015 | No |
| s&box | 1892930 | 27015 | 27016 | No |
| Saleblazers | 3099600 | 7777 | 27015 * | No |
| Sapiens | 2886350 | 16161 | 16162 * | No |
| Satisfactory | 1690800 | 7777 | 15777 * | No |
| SCP: 5K | 884110 | 7777 | 27015 | No |
| SCP: Secret Laboratory | 996560 | 7777 | 7777 * | No |
| SCUM | 3792580 | 7042 | 7043 | No |
| Serious Sam 2017 | 564390 | 27015 | 27015 * | No |
| Serious Sam 3: BFE | 41080 | 27015 | 27016 * | No |
| Serious Sam Classics: Revolution | 299310 | 27015 | 27015 * | No |
| Serious Sam HD: The First Encounter | 41005 | 27015 | 27016 * | Yes |
| Serious Sam HD: The Second Encounter | 41015 | 27015 | 27016 * | No |
| Ships At Sea | 3951240 | 7777 | 15000 * | No |
| Silica | 2738040 | 26900 | 26901 * | No |
| Smalland: Survive the Wilds | 808040 | 7777 | 27015 * | No |
| Sniper Elite 4 | 568880 | 27005 | 27010 | No |
| Soldat | 638500 | 23073 | 23073 * | No |
| Sons Of The Forest | 2465200 | 8766 | 27016 | No |
| Soulmask | 3017310 | 8777 | 27016 | No |
| Space Engineers | 298740 | 27016 | 27016 | No |
| Squad | 403240 | 7787 | 27165 * | No |
| Squad 44 (Post Scriptum) | 746200 | 7787 | 27165 | No |
| Starground | 3754950 | 7777 | 27015 * | No |
| StarRupture | 3809400 | 7777 | 27015 * | No |
| Stationeers | 600760 | 27016 | 27015 * | No |
| Stormworks: Build and Rescue | 1247090 | 25564 | 25564 * | No |
| Subsistence | 1362640 | 7777 | 27015 * | No |
| Sunkenland | 2667530 | 27015 | 27015 * | No |
| Survive the Nights | 1502300 | 7950 | 7950 | No |
| Sven Co-op | 276060 | 27015 | 27015 | No |
| Synergy | 17525 | 27015 | 27015 | No |
| Takedown: Red Sabre | 261020 | 7777 | 27015 | Yes |
| Team Fortress 2 | 232250 | 27015 | 27015 | No |
| Team Fortress 2 Classified | 3557020 | 27015 | 27015 | No |
| Team Fortress 2: Gold Rush | 4007540 | 27015 | 27015 | No |
| Team Fortress 2008 | 955080 | 27015 | 27015 | No |
| Team Fortress Classic | 90 | 27015 | 27015 | No |
| Terraria | 105610 | 7777 | 7777 * | Yes |
| The Forest | 556450 | 27015 | 27016 | No |
| The Front | 2612550 | 7777 | 27015 | No |
| The Haunted: Hell's Reach | 43210 | 7777 | 27015 * | Yes |
| The Isle | 412680 | 7777 | 27015 | No |
| The Isle (Evrima) | 412680 | 7777 | 27015 * | No |
| The Riftbreaker | 4114030 | 6321 | 6321 * | No |
| Tower Unite | 439660 | 7777 | 27016 | No |
| Treason | 1875500 | 27015 | 27015 | No |
| Undoing | 805210 | 7777 | 27015 * | No |
| Unturned | 1110390 | 27015 | 27016 | No |
| V Rising | 1829350 | 9876 | 9877 | No |
| Valheim | 896660 | 2456 | 2457 | No |
| VEIN | 2131400 | 7777 | 7778 | No |
| Warfork | 1136510 | 44400 | 44400 * | No |
| Wickland | 332510 | 7778 | 7778 * | No |
| Windrose | 4129620 | 7777 | 27015 * | No |
| Wreckfest | 361580 | 27015 | 27016 * | No |
| Wreckfest 2 | 3519390 | 30100 | 27015 * | No |
| Wurm Unlimited | 402370 | 3724 | 27016 | No |
| Zero World | 2070070 | 7777 | 27015 * | No |
| Zombie Panic! Source | 17505 | 27015 | 27015 | No |

## Corrections and new games

The source of this table is the [built-in definition library](https://github.com/ubidzz/Synix-Control-Panel/tree/v1.0.24/SynixApp/Database/GameDefinitions).

If a profile needs correction, report the affected game/version, operation, redacted error, and official dedicated-server documentation through [GitHub Issues](https://github.com/ubidzz/Synix-Control-Panel/issues). Do not supply passwords, tokens, or private server files.

See [Development & Game Definitions](https://github.com/ubidzz/Synix-Control-Panel/wiki/Development-and-Game-Definitions) for the contribution workflow.
