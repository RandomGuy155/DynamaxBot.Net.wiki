# Welcome to the DynamaxBot.Net Wiki

**DynamaxBot.Net** is an online-only **Pokémon Sword & Shield Dynamax Adventure** hosting bot built on `.NET 10`, `SysBot.Base`, `PKHeX.Core`, and `Discord.Net` slash commands.

## Prerequisites
* **Custom Firmware Switch**: Atmosphere with [`sys-botbase`](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Install-sys-botbase) (Wi-Fi) or [`usb-botbase`](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Install-usb-botbase) (USB) **v2.5 or higher**.
  * Avoid RAM-shifting sysmodules or overlays (`ovlloader`, `dmnt`, etc.) that can interfere with memory reads and inputs.
* **Game**: Pokémon Sword (`0100ABF008968000`) or Pokémon Shield (`01008DB008C2C000`) updated to **v1.3.2**, with the Crown Tundra DLC installed and the introductory Peony Dynamax Adventure completed.
* **Nintendo Switch Online**: An active NSO subscription and working internet connection are required for online lobby hosting.
* **Windows PC**: [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) (required when running framework-dependent builds).

## Quick Start
1. **Install botbase** on your Nintendo Switch using either [Install sys-botbase](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Install-sys-botbase) (Wi-Fi) or [Install usb-botbase](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Install-usb-botbase) (USB).
2. **Prepare your save in-game** (see [Dynamax Adventure](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Dynamax-Adventure#in-game-setup) for full details):
   * Set in-game **Text Speed** to **Fast**.
   * Stand in the **Max Lair** overworld directly facing the scientist (so pressing `A` opens the standard Dynamax Adventure prompt).
3. **Configure Hub Settings**:
   * Launch `SysBot.exe` and open the **Hub** tab.
   * Set `ConsoleLanguage` (under `FeatureToggle`) to match your Switch's system language when using the default `ConsoleLanguageSpecific` screen detection.
   * Configure your `DynamaxAdventure` settings (`LobbyMode`, `RaidCode`, `LairBall`, `BossBall`, Discord channels, etc.) and `Discord` settings (`Token`, `SlashMainGuild`, etc.).
4. **Add & Start Your Bot**:
   * Open the **Bots** tab.
   * Choose your connection protocol:
     * **WiFi**: Enter your Switch's local IP address (port is automatically fixed to `6000`).
     * **USB**: Enter your USB port number in the Port field.
   * Click **Add**, select the bot or click **Start All**, and monitor progress in the **Logs** tab or Discord.

## UI Controls (`Bots` Tab)
* **Start All / Stop All**: Starts or stops all configured bots. Holding `Ctrl` or `Shift` while clicking **Stop All** toggles **Idle** / **Resume** behavior.
* **Context Menu** (right-click a bot row): `Start`, `Stop`, `Idle`, `Resume`, `Restart`, or `Remove`.
* **Idle vs. Stop**: Requesting **Idle** lets the bot finish its current adventure before pausing cleanly instead of interrupting mid-raid.
