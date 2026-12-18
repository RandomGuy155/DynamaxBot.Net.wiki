# Timing Settings (`Timings`)

Configure these under **Hub** -> **Timings** in `SysBot.exe` if your Nintendo Switch loads menus, DLC checks, or online connections slower than default.

## Opening the Game
| Setting | Default | Description |
| :--- | :--- | :--- |
| `ExtraTimeLoadProfile` | `0` | Extra milliseconds to wait for user profiles to appear when starting the game. |
| `ExtraTimeCheckDLC` | `0` | Extra milliseconds to wait during the Switch's DLC/ownership check on launch. |
| `ExtraTimeLoadGame` | `5000` | Extra milliseconds to wait after launching the game before pressing `A` on the title screen. |
| `ExtraTimeLoadOverworld` | `3000` | Extra milliseconds to wait for the overworld to finish loading after pressing `A` on the title screen. |

## Closing the Game
| Setting | Default | Description |
| :--- | :--- | :--- |
| `ExtraTimeReturnHome` | `0` | Extra milliseconds to wait after pressing `HOME` to minimize the game. |
| `ExtraTimeCloseGame` | `0` | Extra milliseconds to wait after closing the game from the HOME menu. |

## Miscellaneous & Connection
| Setting | Default | Description |
| :--- | :--- | :--- |
| `ExtraTimeConnectOnline` | `0` | Extra milliseconds to wait after pressing `+` in Y-Comm to connect to the internet. |
| `KeypressTime` | `0` | Extra milliseconds to wait after each button press when navigating Switch HOME menus. |
| `AvoidSystemUpdate` | `false` | Performs an extra `UP` + `A` input when launching the game to dismiss system update prompts. |
| `ReconnectAttempts` | `30` | Number of times to retry reconnecting after a dropped connection (`-1` retries indefinitely). |
| `ExtraReconnectDelay` | `0` | Extra milliseconds added to the 30-second base delay between reconnect attempts. |