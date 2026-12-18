# Install sys-botbase (Wi-Fi)

`DynamaxBot.Net` requires `sys-botbase` **v2.5 or higher** when connecting over Wi-Fi.

1. Download the latest release of [sys-botbase](https://github.com/olliz0r/sys-botbase/releases).
2. Extract and copy the `atmosphere` folder to the root of your Switch's SD card.
3. Make sure no RAM-shifting sysmodules or overlays (such as `ovlloader` or `dmnt` configs that alter heap/process layout) interfere with `sys-botbase`.
4. Reboot your Switch into CFW (Atmosphere).
5. On your Switch, go to **System Settings** -> **Internet** and note your Switch's local **IP Address**.
6. In `SysBot.exe` (**Bots** tab):
   * Select **WiFi** as the protocol.
   * Enter your Switch's **IP Address** (the port is hidden and automatically set to `6000`).
   * Click **Add**.