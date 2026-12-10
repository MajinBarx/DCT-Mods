# DCT Mods

Small data mods for **DataCenter Tycoon**, built on [DCT ModKit](https://github.com/MajinBarx/DCTModKit).
Every mod has its own release, so you can pick only the ones you want.

> Unofficial community project. Not affiliated with or endorsed by the developer of DataCenter Tycoon.

| Mod | What it does | Download |
|---|---|---|
| [LongerCables](LongerCables) | Maximum cable length 20 m → **50 m** | [v1.0.0](https://github.com/MajinBarx/DCT-Mods/releases/tag/LongerCables-v1.0.0) |
| [FewerRepairs](FewerRepairs) | Breakdowns happen **half as often** | [v1.0.0](https://github.com/MajinBarx/DCT-Mods/releases/tag/FewerRepairs-v1.0.0) |
| [QuickHands](QuickHands) | Hold-to-repair actions, selling and harness take **half the time** | [v1.0.0](https://github.com/MajinBarx/DCT-Mods/releases/tag/QuickHands-v1.0.0) |
| [LongReach](LongReach) | Interaction reach 4 m → 7 m, cable point reach 9 m → 15 m | [v1.0.0](https://github.com/MajinBarx/DCT-Mods/releases/tag/LongReach-v1.0.0) |
| [BetterBots](BetterBots) | Bots carry 4 instead of 2 items and fly 50 % faster | [v1.0.0](https://github.com/MajinBarx/DCT-Mods/releases/tag/BetterBots-v1.0.0) |

All values were verified in game with DataCenter Tycoon (UE 5.8), UE4SS v4.0.0 and DCT ModKit v0.1.0.

## Install

1. Install [DCT ModKit](https://github.com/MajinBarx/DCTModKit#installation) (includes UE4SS setup).
2. Download the zip of each mod you want from its release.
3. Extract it into `DataCenter Tycoon\DCTMods\`, so that `DCTMods\<Mod>\mod.json` exists.
4. Restart the game. `ue4ss\UE4SS.log` lists every loaded mod.

The mods are plain JSON (`tweaks/*.json`): no code, nothing written to your save, and everything returns to
default when a mod is removed. Edit the numbers to taste and press **Ctrl+F7** in game to reload them.

## Releases

Tags follow `<ModId>-v<version>`, e.g. `LongerCables-v1.0.0`. Each release contains one zip with one mod folder.

## License

MIT, see [LICENSE](LICENSE).
