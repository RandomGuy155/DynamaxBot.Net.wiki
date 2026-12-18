# Discord Integration

DynamaxBot.Net includes built-in Discord integration powered by **Discord Slash Commands**.

---

## Setup

1. Create an application and bot in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Under **Bot**, copy your **Token** and enable **Server Members Intent** / **Message Content Intent** if needed for role/channel lookups, then invite the bot to your server with both the `bot` and `applications.commands` OAuth2 scopes.
3. Open `SysBot.exe` -> **Hub** tab -> expand **Discord**:
   * Paste your bot token into `Token`.
   * Set `SlashMainGuild` to your Discord server (Guild) ID so slash commands register immediately on startup (global registration without a main guild can take Discord longer to propagate).
   * Configure `ChannelWhitelist`, `RoleSudo`, `GlobalSudoList`, and channel IDs under `DynamaxAdventure` (or configure channels directly in Discord using `/lair-channel`, `/owner`, `/log`, and `/echo`).
4. Restart `SysBot.exe`. If you ever need to force Discord to re-register slash commands, clear `SlashCommandHash` and restart.

---

## Discord Settings (`Discord`)

| Setting | Default | Description |
| :--- | :--- | :--- |
| `Token` | `""` | Discord bot login token. |
| `ModuleBlacklist` | `""` | Comma-separated list of command modules to exclude from loading on startup. |
| `AsyncCommands` | `false` | Whether Discord commands execute asynchronously or synchronously. |
| `BotGameStatus` | `"SWSH RaidBot"` | Custom "Playing ..." status shown on the Discord bot profile. |
| `SlashCommandHash` | `""` | Hash of the last registered slash command set. Clear this to force re-registration on next startup. |
| `SlashMainGuild` | `0` | Main Discord server ID where slash commands register quickly on startup. |
| `HelloResponse` | `"Hi {0}!"` | Reply template for `/hello` (`{0}` formats the calling user). |
| `RoleSudo` | Empty (`AllowIfEmpty = false`) | Discord role IDs granted sudo permissions. |
| `UserBlacklist` | Empty | Discord user IDs blocked from using bot commands. |
| `ChannelWhitelist` | Empty | Channel IDs where commands are accepted (empty allows all channels unless restricted per command). |
| `GlobalSudoList` | Empty | Discord user IDs granted global sudo access to the Bot Hub. |
| `AllowGlobalSudo` | `true` | Enables or disables global sudo access. |
| `LoggingChannels` | Empty | Channel IDs where bot console logs are mirrored. |
| `EchoChannels` | Empty | Channel IDs where special echo notifications are sent. |
| `ReplyCannotUseCommandInChannel` | `true` | Replies with an error when a user runs a command in a non-whitelisted channel (`false` ignores silently). |

---

## Available Slash Commands

### Max Lair Commands (Public / Request Channels)
* `/lair request <species>` — Request a specific Max Lair Legendary boss path (or `Any`) and enter the request queue.
* `/lair cancel` — Cancel your pending raid request(s) in the queue.
* `/bosses` — Show the list of available Max Lair boss Pokémon.
* `/lairqueue` — View the current raid request queue.
* `/online` — Check the current online/lobby status of the Max Lair bot.

### General Commands
* `/hello` — Say hello to the bot.
* `/ping` — Check that the bot is responsive.
* `/help` — List available slash commands.
* `/info` — Display information about the bot.

### Extra Utilities
* `/legality` — Verify an attached Pokémon file for legality.
* `/batch info` — Get info about a batch editor property.
* `/batch validate` — Validate batch editor instructions.
* `/batch apply` — Apply batch editor instructions to an attached file.

### Sudo Commands (Requires `RoleSudo` or `GlobalSudoList`)
* `/lair-channel add-raid-info` / `remove-raid-info` — Add or remove the current channel from `RaidInfoChannels`.
* `/lair-channel add-shiny` / `remove-shiny` — Add or remove the current channel from `ShinyResultsChannels`.
* `/lair-channel add-raid-request` / `remove-raid-request` — Add or remove the current channel from `RaidRequestChannels`.
* `/bot status` — View status of connected Switch bots.
* `/bot start` / `stop` / `idle` / `change` / `restart` — Manually control bots by IP address/port.
* `/log here` / `info` / `clear` / `clear-all` — Manage Discord logging channels.
* `/echo here` / `info` / `clear` / `clear-all` — Manage Discord echo channels.
* `/sudo blacklist-user` / `unblacklist-user` / `blacklist-ids` / `unblacklist-ids` / `blacklist-comment` / `blacklist-summary` — Manage blacklisted Discord users.
* `/status` — Get the status of the bot hub environment.

### Owner Commands (Bot Application Owner Only)
* `/owner add-sudo` / `remove-sudo` — Add or remove a user from `GlobalSudoList`.
* `/owner add-channel` / `remove-channel` — Add or remove the current channel from `ChannelWhitelist`.
* `/owner check` — Verify bot permissions in whitelisted channels.
* `/owner leave` / `leave-guild` / `leave-all` — Leave Discord servers.
* `/owner shutdown` — Shut down the entire bot process.