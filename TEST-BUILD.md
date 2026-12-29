# Unofficial test build

This is a fan's test copy of [OpenSmash-Ultimate](https://github.com/OpenSmash-Ultimate/OpenSmash-Ultimate) (the 0.6.4 pre-release, commit 608cf389) with four changes. It is not made or supported by the OpenSmash team: please don't report its problems to them.

**It does not contain the game.** You build it on your own PC from your own dump of the game, version 13.0.5, with your own keys. Never upload or send anybody the built game.

## What is different
1. **Rooms:** Local Wireless lists up to 24 rooms on Linux and macOS, not 10.
2. **Watching:** two players in a Battle Arena keep rollback while others are in the arena, and the arena says whether rollback is on.
3. **Controllers (Linux):** no crash when a controller drops out or is plugged in.
4. **Less input delay (being tested):** up to 2 frames less than Auto. Player 1's game chooses it for both players. `SSBU_RB_DELAY_LESS=0` gives plain Auto back.

Tested on one Linux PC only, with several games and simulated lag. The changes were never run on Windows or macOS.

## Install
Get this branch: **Code > Download ZIP** on this page. Unpack it into a new folder of its own, not over an OpenSmash you already have. On Windows use a short path such as `C:\OpenSmash-Test`, not the Desktop or Documents.

**Windows:** open PowerShell in that folder and run

```
powershell -ExecutionPolicy Bypass -File tools\install_opensmash.ps1 -NoUpdate
```

**Linux:** open a terminal in that folder and run

```
bash install-opensmash.sh --no-update
```

It asks for your game, keys and online name, then builds. Keep the "no update" part, and say no if the launcher offers an update: an update puts the official files back.

## Test
- Both players need this build and the same mods.
- Play a 1v1 in a Battle Arena, then swap who is player 1, so that each of you has chosen the delay once.
- The number beside the ping in the fight is the input delay.
- Note whether moves feel quicker, and whether the other player jumps or teleports more.
