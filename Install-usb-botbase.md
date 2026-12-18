# Install usb-botbase (USB)

`DynamaxBot.Net` requires `usb-botbase` **v2.5 or higher** when connecting over USB.

1. Download the latest release of [USB-Botbase (Koi-3088's fork)](https://github.com/Koi-3088/USB-Botbase/releases) and copy its `atmosphere` folder to the root of your Switch's SD card.
2. Reboot your Switch into CFW (Atmosphere) and connect your Switch to your PC via a data-capable USB cable.
3. Download [Zadig](https://zadig.akeo.ie/), open it, and click **Options** -> **List All Devices**.
4. Select **Nintendo Switch**, choose **libusbK** as the target driver, and click **Replace Driver / Reinstall Driver**.
5. Download and install the `libusb-win32` filter driver if required by your system, open **Install a device filter**, and select your Nintendo Switch.
6. Open Windows **Device Manager**, expand **libusbK Devices**, right-click your Nintendo Switch -> **Properties**, and note your USB port number without leading zeroes.
7. In `SysBot.exe` (**Bots** tab):
   * Select **USB** as the protocol (this reveals and unlocks the **Port** field).
   * Enter your USB port number in **Port**.
   * Click **Add**.