<a name="wifi_trouble"></a>

## esp2ino's Web Interface Doesn't Load

If you can't access esp2ino at http://esp2ino.local, try http://10.0.0.1.

## esp2ino is in Safe Mode

esp2ino boots into safe mode when it encounters a problem in "normal" mode. Safe mode protects the device from permanent damage while still allowing you to flash new firmware.

esp2ino's safe mode lacks many of the features available in "normal" mode. Safe mode cannot:

1. Display a useful web interface.
2. Connect to your home Wi-Fi network.
3. Download firmware from the internet.
4. Provide you with a backup of the factory firmware.

esp2ino's web interface is replaced with a "Safe Mode" message when the device boots into this mode.

### Flashing Firmware in Safe Mode

Follow these steps to flash firmware to esp2ino in safe mode:

1. If you're connected to the esp2ino Wi-Fi network, switch back to your regular Wi-Fi network.
2. Download the third party firmware file you wish to flash onto your computer.
3. Download and install [Postman](https://www.postman.com/). You'll need to create an account first (sorry).
4. Download and open the esp2ino safe mode Postman collection from this repo's [releases](https://github.com/elahd/esp2ino/tree/main/release) folder.
5. Connect to the esp2ino Wi-Fi network.
6. Select your firmware file from the Upload Firmware tab in Postman (arrow 1), then press Send (arrow 2).

  ![Arrows pointing to action elements in esp2ino's Postman collection.](resources/screenshots/esp2ino_postman.png)
7. Wait. Uploading firmware to esp2ino is _really_ slow. Expect the upload process to run for up to 10 minutes without showing any signs of progress.<br>
8. Follow steps 6 and 7 in the [standard flashing instructions](Home#flash_custom_firmware_step_6).

## Device Boots Back Into esp2ino After Flashing Third Party Firmware

Your device may boot into esp2ino after you flash your third party firmware from esp2ino, indicating an issue with your custom firmware file.

This usually happens when downloading firmware (via Custom URL) from a website with browser redirects. (GitHub does this, as do many others.) If you run into this issue, try downloading the firmware to your computer and flashing it via esp2ino's Upload File mode.

## Device Boots Into Wyze Firmware After Flashing esp2ino

This usually indicates that your device can't access esp2ino's firmware repository at ota.elahd.com. Try flashing again later. If you're still having trouble, post to [discussions](https://github.com/elahd/esp2ino/discussions).

## Tasmota Keeps Rebooting

You may find that Tasmota reboots every 30 seconds. To stop this, you need to purge Wyze's Wi-Fi calibration data from the plug's flash chip. Perform the below steps *as fast as you can!* You need to beat the 30 second reboot timer.

1. Load the device's Tasmota UI in your web browser.

2. Load the Tasmota console. If your device has the IP address `192.168.1.100`, you can access the console at `http://192.168.1.100/cs`,

    <!-- ![Tasmota Wi-Fi Network](resources/screenshots/wyze_plug_flasher_tasmota_console.png) -->

3. Enter `Reset 5` in the command input field and hit `Enter`. The device will reboot.
4. After the device reboots, unplug it. That is, physically remove it from the electrical outlet for a few seconds.
5. Plug the device back in.

<a name="support"></a>

## Requesting Support

If you're running into trouble with esp2ino, start a discussion at <https://github.com/elahd/esp2ino/discussions>. If you've already loaded esp2ino onto your device, be sure to include the device's debug information. You can load this data by clicking on "Show Device Information" at the bottom of the esp2ino web UI.
