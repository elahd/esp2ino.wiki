<a name="wyzeupdater_source"></a>
## Running WyzeUpdater From Source

The WyzeUpdater scripts released with esp2ino are packaged as single-file executables using [PyInstaller](https://www.pyinstaller.org/). PyInstaller takes care of package dependencies, making the install process easier for most users. If you're using Linux or are running into trouble using a pre-packaged WyzeUpdater build, you can install WyzeUpdater's dependencies manually.

1. Install [Python 3](https://www.python.org/downloads/) and [git](https://git-scm.com/) using your operating system's standard installers.
2. Create a folder on your computer to hold all of the files required for this project. This guide assumes `c:\esp2ino`.
3. Open a command prompt in the project folder.
4. From the command prompt, download and install [pip](https://pip.pypa.io/en/stable/installing/):
   
        curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
        python3 get-pip.py

5. Clone the `remote-url` branch of [WyzeUpdater](https://github.com/elahd/WyzeUpdater) into `c:\esp2ino` so that `wyze_updater.py` is accessible at `c:\esp2ino\WyzeUpdater\wyze_updater.py`. From `c:\esp2ino`, run:
        
        git clone https://github.com/elahd/WyzeUpdater.git
        cd WyzeUpdater
        git switch remote-url

6. Use pip to install Python dependencies. From `c:\esp2ino\WyzeUpdater`, run:

        pip install -r requirements.txt

7. Run WyzeUpdater from `c:\esp2ino\WyzeUpdater` as:

   `python3 wyze_updater.py list` 

<a name="firmware_req"></a>
## Requirements for Third Party Firmware

Third party firmware must meet the below requirements:

1) **Smaller than your idle OTA partition.**  For Wyze devices, this is 983,040 bytes. For all others, click on "Show Device Info" at the bottom of the esp2ino web interface. The idle OTA partition size is the value in parentheses next to `Idle Partition:`.
2) **Not compressed.** That is, the file must end in `.bin` and not `.bin.gz`.
3) **Accessible without SSL.** That is, with a URL starting with `http`, not `https`.

If you want to load firmware that is only available via SSL (e.g.: ESPurna on GitHub), download the binary to your computer and upload via [Uploading Firmware From Your Computer](#firmware_local).

<a name="wifi_fallback"></a>
## Fallback / Offline Mode

If esp2ino can't connect to your Wi-Fi network within 2 minutes of turning on, it'll enter fallback mode. In fallback mode, esp2ino will start a Wi-Fi access point named `esp2ino`.

You can load firmware onto the device when it's in fallback mode as follows:

1. Power cycle your device and wait 2 minutes.
2. Connect to the `esp2ino` Wi-Fi network. If you don't see this Wi-Fi network, esp2ino may already be connected to your router. See [Troubleshooting Wi-Fi](Troubleshooting.md#wifi_trouble).
3. Access esp2ino in a web browser at `http://10.0.0.1`.
4. Load third party firmware via [Uploading Firmware From Your Computer](#firmware_local).

<a name="firmware_local"></a>
## Uploading Firmware From Your Computer

You can upload firmware to esp2ino from your computer by spinning up a simple Python web server. The instructions below assume that you're using Windows, are working in `c:\esp2ino`, and are installing Tasmota. You can install from your computer using either [fallback mode](#wifi_fallback) or the "normal" Wi-Fi network mode.

1. Build WyzeUpdater from source via [Running WyzeUpdater From Source](#wyzeupdater_source).
2. Download the [latest Tasmota bin](https://github.com/arendst/Tasmota/releases) into  `c:\esp2ino` so that it is accessible as `c:\esp2ino\thirdparty.bin`. *Be sure to use the full, uncompressed installer with the filename `tasmota.bin`.* From `c:\esp2ino`, run:

        curl -L http://ota.tasmota.com/tasmota/release/tasmota.bin -o thirdparty.bin

3. If you downloaded  `tasmota.bin` using a web browser, be sure to rename it to `thirdparty.bin`.
4. Run a Python web server to make `thirdparty.bin` available to esp2ino. From `c:\esp2ino`, run:

        python -m http.server 8080

    You'll see the following if the web server has started successfully:

        Serving HTTP on :: port 8080 (http://[::]:8080/) ...
5. [Get your computer's IP address](https://lifehacker.com/how-to-find-your-local-and-external-ip-address-5833108).
6. Follow esp2ino's [main installation instructions](Installation.md). In step 3, use the Custom URL `http://YOURIP/thirdparty.bin`. That is, if your IP address is 192.168.1.100, you would enter `http://192.168.1.100/thirdparty.bin`.
7. Continue with the main installation instructions.
8. Kill the Python web server by pressing `Ctrl + C` in the command prompt window.