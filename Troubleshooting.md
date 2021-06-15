<a name="wifi_trouble"></a>
## Troubleshooting Wi-Fi

esp2ino tries to connect to Wi-Fi through the following steps:

1. Look for Wi-Fi credentials saved by the Wyze firmware.
2. Look for Wi-Fi credentials saved using ESP8266_RTOS_SDK's Wi-Fi libraries (non-Wyze firmware).
3. Wait for Wi-Fi credentials via ESP-Touch.
4. If esp2ino can't connect to Wi-Fi within 2 minutes of turning on, it'll enter fallback mode. In fallback mode, esp2ino will start a Wi-Fi access point named `esp2ino`.

If you can't access esp2ino from a web browser at `http://esp2ino.local`, try the following steps in order:

1. **Check if already connected.** Log into your router to see if esp2ino is conencted to your network. If it is, you can access esp2ino in your web browser using the device's IP address (e.g.: `http://192.168.1.100`) instead of `http://esp2ino.local`.
2. **Try to connect using EspTouch.** See [Manually Connecting esp2ino to Wi-Fi](#smartconfig), below.
3. **Use fallback mode.** See [Fallback / Offline Mode](Advanced%20Installation.md#wifi_fallback).

<a name="smartconfig"></a>
## Manually Connecting esp2ino to Wi-Fi

esp2ino may run into trouble connecting to your Wi-Fi network. You can manually connect esp2ino to Wi-Fi using the following steps:

1. Download an EspTouch app on [iOS (Official Release)](https://apps.apple.com/tr/app/espressif-esptouch/id1071176700) or [Android (Third Party)](https://play.google.com/store/apps/details?id=com.khoazero123.iot_esptouch_demo).
2. Connect your phone to the network to which you want your Wyze device to connect. This must be a 2.4Ghz network.
3. Power cycle your esp2ino. You have 2 minutes after plugging in the device to complete the next step.
4. Open the Esptouch app. Enter your Wi-Fi password, hit Confirm, then wait a few seconds.
5. If you see a confirmation message with the device's IP address, it's successfully connected to your network. You can access esp2ino through a web browser using that address.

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
If you're running into trouble with esp2ino, start a discussion an issue at https://github.com/elahd/esp2ino/discussions. If you've already loaded esp2ino onto your device, be sure to include the device's debug information. You can load this data by clicking on "Show Device Information" at the bottom of the esp2ino web UI.