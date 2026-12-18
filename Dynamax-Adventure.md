# Dynamax Adventure Bot

`DynamaxAdventureBot` hosts **online Dynamax Adventures** in Pokémon Sword and Shield (v1.3.2), handles Discord raid requests via a FIFO queue, injects the selected boss path, automates battles and captures, captures screenshots with `PixelPeek`, and posts shiny results and `.pk8` files to Discord.

---

## In-Game Setup
1. Own **Pokémon Sword** or **Pokémon Shield** (v1.3.2) with the **Crown Tundra** DLC.
2. Complete the introductory Peony Dynamax Adventure so normal Max Lair runs are unlocked.
3. Open your in-game **Options** and set **Text Speed** to **Fast**.
4. Ensure your Switch has an active **Nintendo Switch Online** subscription and can connect online.
5. Position your character inside the **Max Lair** facing the scientist (press `A` once manually to confirm you get the standard Dynamax Adventure prompt, then back out to the overworld).
6. Make sure `ConsoleLanguage` in the **Hub** tab matches your Switch's system language (when `ScreenDetection` is `ConsoleLanguageSpecific`, the default).

> **Online Safety:** One-hit KO cheats are **explicitly disabled** before connecting online (`EnsureInstantKillDisabled`). This bot plays adventures online without 1HKO memory hacks.

---

## How the Bot Works

### 1. Pre-Raid Preparation
* Verifies your game is already connected online in Y-Comm; only opens Y-Comm (`Y` -> `+`) if disconnected.
* Automatically injects `900` of your configured `LairBall`, `900` of `BossBall`, and `900` **Dynite Ore** so you never run out of balls or entry ore.
* If `ResetLegendaryCaughtFlag` is enabled, clears the Legendary caught flags before starting so you can keep hunting Legendary bosses repeatedly.

### 2. Queue, Boss Selection & Lobby Modes
* **User Requests (`/lair request <species>`)**:
  * Managed by a single FIFO queue (`MaxLairRaidManager`). Each non-Team/Owner user can hold 1 pending request at a time and cancel with `/lair cancel`.
  * User-requested raids are **always coded** (using `RaidCode` if set to a valid 8-digit code, otherwise a freshly generated 8-digit code).
  * User-requested lobbies get **one attempt** (~170s lobby wait + rental check within SwSh's 180s timer). If no players join, the bot backs out and moves on to the next queued request or back to random raids.
* **Random / Idle Lobbies** (when the request queue is empty):
  * Picks a random Max Lair Legendary boss and yields immediately if a `/lair request` arrives.
  * Controlled by `LobbyMode`:
    * **`RaidAlwaysOpen`** *(default)*: Always hosts random raids with no link code.
    * **`RaidAlwaysCoded`**: Always hosts random raids with a link code (`RaidCode` or random 8-digit code).
    * **`RemakeOpen`**: Hosts the random boss coded first; if nobody joins, reopens the **same boss** once with no link code; if nobody joins again, rotates to a new random boss.

### 3. Adventure Automation & Smart AI
* **`UseDynamax`**: Automatically Dynamaxes / Gigantamaxes when available during battles.
* **`SmartMoveSelection`**: Evaluates moves (`LairMoveData`) using estimated damage, type effectiveness, abilities, items, Dynamax power, terrain, and invalid/locked-move checks instead of blindly clicking the first move.
* **`CatchLairPokemon` / `UpgradePokemon`**: Controls whether intermediate Pokémon are caught and whether stronger caught Pokémon swap into your team.

### 4. Shiny Checking & Rewards
* On victory, the bot inspects all 4 reward slots.
* If any Pokémon is shiny, it selects the **first shiny found**, captures a Switch screenshot via `PixelPeek`, and posts an embed with stats, screenshot, and `.pk8` attachment to every channel in `ShinyResultsChannels`.
* If none are shiny, it skips taking a Pokémon and exits cleanly.

### 5. Stuck / Hang Failsafe
* If a raid exceeds `RaidTimeLimitMinutes` (default `40` minutes), the bot closes and restarts the game so it never stays stuck indefinitely.

---

## Configuration (`DynamaxAdventure`)

### General & Failsafe
| Setting | Default | Description |
| :--- | :--- | :--- |
| `ScreenOff` | `false` | Turns off the Switch screen during normal bot operation to save power. |
| `RaidTimeLimitMinutes` | `40` | Failsafe timeout in minutes; restarts the game if a raid runs past this limit (`0` disables). |

### Online & Lobby
| Setting | Default | Description |
| :--- | :--- | :--- |
| `LobbyMode` | `RaidAlwaysOpen` | Random raid link code behavior: `RaidAlwaysOpen`, `RaidAlwaysCoded`, or `RemakeOpen`. User requests are always coded. |
| `RaidCode` | `""` | Fixed 8-digit link code for coded raids. Leave blank to generate a random 8-digit code each raid. |

### Max Lair & Catching
| Setting | Default | Description |
| :--- | :--- | :--- |
| `ResetLegendaryCaughtFlag` | `true` | Clears Legendary caught flags before each raid so you can keep hunting after catching one. |
| `CatchLairPokemon` | `true` | Catch non-Legendary adventure Pokémon so they can be checked for shininess at the end. |
| `UpgradePokemon` | `false` | Swap in a newly caught Pokémon if its base stat total is higher than your current Pokémon's. |
| `LairBall` | `Poke` | Ball injected (`900`) and used for regular Dynamax Adventure Pokémon. |
| `BossBall` | `Poke` | Ball injected (`900`) and used for the Legendary boss. |
| `UseDynamax` | `true` | Dynamax / Gigantamax when available during online raid battles. |
| `SmartMoveSelection` | `true` | Choose the highest-estimated-damage move each turn instead of always picking the highlighted move. |

### Discord Channels
| Setting | Default | Description |
| :--- | :--- | :--- |
| `RaidInfoChannels` | Empty | Channel IDs where lobby announcements, codes, battle updates, and completion embeds are posted. |
| `ShinyResultsChannels` | Empty | Channel IDs where shiny finds, screenshots, and `.pk8` files are posted. |
| `RaidRequestChannels` | Empty | Channel IDs where `/lair request` is allowed. If empty, requests are allowed in any whitelisted channel. |