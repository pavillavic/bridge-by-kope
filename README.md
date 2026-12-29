# bridge by kope

**Android 11+ · Freeware · Closed source · Alpha 0.5.0**

**KopeLab is now bridge by kope.** Use scrcpy to mirror and control another Android device from your phone. Install apps, monitor performance, remove duplicate files and access ADB tools directly on Android.

[**Download Alpha 0.5.0 for Android**](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.5.0-dev/bridge-by-kope-0.5.0-dev.apk) · [Release notes](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.5.0-dev) · [SHA-256](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.5.0-dev/SHA256SUMS.txt)

[Quick start](#quick-start) · [Wireless ADB](#wireless-adb) · [Installation and testing](#installation-and-testing) · [DeployX 2.0 for Windows](https://github.com/pavillavic/DeployX)

[**User manual**](MANUAL.md) · [Screen mirroring and remote control](MANUAL.md#screen-mirroring-and-remote-control) · [ADB and Platform Tools](MANUAL.md#adb-and-platform-tools) · [All 26 screenshots](GALLERY.md) · [Changelog](CHANGELOG.md)

**Screen mirroring and remote control**

Open **Control → Screen mirroring → Device 1** to set up another Android over Wi-Fi. For a cable, use **Control → Connect by USB OTG**. Mirroring starts in view-only mode. Turn on **Allow touch and keyboard** before connecting to use gestures, type text and navigate the other device from bridge by kope.

[Pair another Android](MANUAL.md#pair-another-android-over-wi-fi) · [Viewer controls](MANUAL.md#view-and-control-the-other-screen) · [Video and audio](MANUAL.md#video-quality-audio-and-recording) · [Virtual display and Multiview](MANUAL.md#virtual-display-and-multiview)

<a href="images/0.5.0/home.png"><img src="images/0.5.0/home.png" width="290" alt="bridge by kope home in dark mode with battery, RAM and storage readings"></a>

*Galaxy S21+ · Sample device data · English interface*

## Screenshots

*bridge by kope 0.5.0 Alpha · English interface · Sample device data*

| **Home**<br><a href="images/0.5.0/home.png"><img src="images/0.5.0/home.png" width="240" alt="Home"></a> | **Installer**<br><a href="images/0.5.0/install.png"><img src="images/0.5.0/install.png" width="240" alt="Installer"></a> |
| :---: | :---: |
| **Control**<br><a href="images/0.5.0/screen.png"><img src="images/0.5.0/screen.png" width="240" alt="Control"></a> | **Monitor**<br><a href="images/0.5.0/monitor.png"><img src="images/0.5.0/monitor.png" width="240" alt="Monitor"></a> |
| **Wi-Fi pairing**<br><a href="images/0.5.0/pairing.png"><img src="images/0.5.0/pairing.png" width="240" alt="Wi-Fi pairing"></a> | **Remote control**<br><a href="images/0.5.0/remote-control.png"><img src="images/0.5.0/remote-control.png" width="240" alt="Remote control"></a> |
| **Home shortcuts**<br><a href="images/0.5.0/tiles.png"><img src="images/0.5.0/tiles.png" width="240" alt="Home shortcuts"></a> | **Send files**<br><a href="images/0.5.0/files.png"><img src="images/0.5.0/files.png" width="240" alt="Send files"></a> |

[Full gallery](GALLERY.md)

## Feature directory

[Open the user manual](MANUAL.md) for step-by-step instructions, connection requirements and examples.

| Open in bridge by kope | Available actions |
| --- | --- |
| [Screen mirroring and remote control](MANUAL.md#screen-mirroring-and-remote-control) | Set up scrcpy 5.1 over Wi-Fi or USB OTG. Pair, verify, reconnect, change ports, pair again, forget a device or disconnect. |
| [Touch and keyboard](MANUAL.md#view-and-control-the-other-screen) | Switch from view only to interactive control. Tap, long-press, swipe, drag, use multiple fingers, send text, press Enter or Backspace, adjust volume and use Back, Home or Recent apps. |
| [Video and audio](MANUAL.md#video-quality-audio-and-recording) | Select 720 px at 30 fps, 1080 px at 30 fps or 1920 px at 60 fps. Follow rotation, play remote audio and record silent MP4 clips. |
| [Virtual display and Multiview](MANUAL.md#virtual-display-and-multiview) | Configure a separate 1280 × 720 desktop or two Wi-Fi devices. Set options per device, connect both, use stacked or side-by-side views and disconnect individual sessions. |
| [USB OTG](MANUAL.md#connect-by-usb-otg) | Refresh the USB list, select a device, request access, configure video, input, audio and recording, and start or end a USB debugging session. |
| [Devices and local ADB](MANUAL.md#adb-and-platform-tools) | Inspect the local device and profile, open Developer options, detect or enter ports, pair with a code, connect, reconnect automatically, disconnect or revoke access in Android. |
| [Advanced ADB](MANUAL.md#advanced-adb) | Read system settings, user and profile IDs, wireless debugging and battery saver status. Inspect and filter System Logcat. Preview resolution and density, keep or undo changes, restore defaults, forward local TCP ports, run shell commands and review a restart request. |
| [Samsung DeX and displays](MANUAL.md#samsung-dex-and-secondary-displays) | Check DeX status, open Samsung settings, inspect secondary screens by name, ID and size, launch bridge by kope or another app on an eligible display and close the desktop launcher. |
| [Installer](MANUAL.md#installer) | Select a destination, filter compatible package formats and queue up to 20 files. Inspect splits, review, install, retry or remove items. |
| [Duplicates](MANUAL.md#duplicates) | Scan a folder recursively, verify identical files, review paths and space, choose copies to keep, select extras, move eligible media to trash or confirm permanent deletion. |
| [Apps and stores](MANUAL.md#apps-and-stores) | Select this phone or a [paired Android](MANUAL.md#manage-apps-on-another-android). Search and filter apps, inspect permissions, open apps or their settings, request uninstall, export APK or APKS and browse six store catalogs. |
| [Monitor](MANUAL.md#monitor) | Graph CPU, GPU, RAM, battery, storage, network, processes and temperatures. Inspect individual cores and sensors, search and sort processes, adjust timing, pause, resume, compact cards and export CSV data. |
| [Files](MANUAL.md#files) | [Send files](MANUAL.md#send-to-another-device) through Android sharing or choose a paired device. Copy a file or a batch, swap folders, navigate subfolders, show hidden files, refresh, select or clear files, skip existing names and stop a transfer. |
| [Diagnostics](MANUAL.md#diagnostics) | Review device and system details and save a text report. |
| [Activity and logs](MANUAL.md#activity-and-logs) | Review and clear session activity. Pause, refresh, search and export bridge by kope logs. Read, filter and clear a system log snapshot through ADB. |
| [First launch and Home](MANUAL.md#first-launch-and-home) | Choose Basic use, Local ADB or Another Android, skip setup, check live device readings, navigate back or jump Home and open help inside a tool. |
| [Settings, permissions and help](MANUAL.md#settings-permissions-and-help) | Follow the system theme or choose Light or Dark, select a language, review access, open module guides, check version and licenses, revisit setup or replay launch. |
| [ADB operation reference](MANUAL.md#adb-operation-reference) | Look up the Android services and commands behind pairing, display settings, shell, port forwarding, app installation, logs, performance readings and scrcpy sessions. |

## Quick start

1. Download **bridge-by-kope-0.5.0-dev.apk** and open it on Android 11 or later. If you have KopeLab 0.4.0 Alpha, choose **Update**. This alpha uses the same development signing key.
2. Open **Installer**, check the destination and tap **Choose file**. Select a package from a folder or browse with Android.
3. Choose **Android** for the system installer. Review the package and confirm the installation. If Android asks for permission, tap **Review permission**, allow installs from bridge by kope and return to your queue. After pairing, you can also choose **Local ADB**.

**What’s new**

- KopeLab is now **bridge by kope**. Install the update over KopeLab to keep your settings and saved pairings.
- Home puts device readings, Control, Installer and Duplicates first. Apps and Stores now sit side by side.
- The glass navigation bar stays in place as you scroll. This update fixes stuttering and flicker during navigation on the Galaxy S21+.
- Installer filters the folder view to APK, APKM, APKS and XAPK files. Ready Local ADB packages have a direct **Install** action.
- Apps and Installer now include a device selector. Check the selected Android before opening app details or starting an installation.
- Files opens on **Send** with nearby sharing and paired devices together. **Copy** and **Folders** remain available for local transfers.
- Advanced keeps device diagnostics and report export. Use Android’s own shortcut for screenshots.

Open Settings to select System, Light or Dark, change the language or switch off Liquid glass navigation or revisit First launch. Inside a tool, tap the information icon for help or the bridge by kope logo to return home.

## Wireless ADB

For tools on this phone, pair through **Devices**. To pair a different phone, use [Control](MANUAL.md#pair-another-android-over-wi-fi). Local pairing is optional. It enables installation through ADB on the primary profile and device-wide CPU readings.

1. Connect to a trusted Wi-Fi network. Open **Devices** and Android Settings side by side. Go to **Developer options → Wireless debugging**.
2. Select **Pair device with pairing code** and keep the dialog open. In bridge by kope, tap **Detect port** or enter the digits after the colon. Enter the six-digit code from the same dialog and tap **Pair**.
3. Wait for **ADB connected**. For manual reconnection, use the port on the main Wireless debugging screen. It can differ from the pairing port. Turn off wireless debugging when you finish.

## Installation and testing

bridge by kope 0.5.0 Alpha was installed on a Galaxy S21+ running Android 15.  The interface follows your device language by default. Settings offers English, Spanish, French, German, Brazilian Portuguese, Simplified Chinese, Japanese and Russian.

- Installer accepts APK files and compatible XAPK, APKM and APKS packages. Split packages require a base APK and matching parts. Encrypted archives and complex APKS indexes such as `toc.pb` are unsupported.
- Monitor shows which readings are available on your phone. You can export a CSV sample or save the history.
- Duplicates compares files in a folder and its subfolders. Review the copy you want to keep before confirming removal.

## Privacy and distribution

bridge by kope uses Android’s file picker. Pairing codes are temporary. Store links open in your browser. Review exported reports before sharing them. Keep pairing codes, device identifiers and private logs out of public issues.

© 2026 Pablo Villavicencio · [Freeware terms](FREEWARE.txt) · [Third-party notices](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.5.0-dev/THIRD-PARTY-NOTICES.txt)

bridge by kope is free to use. Its source code is private. GitHub’s automatic archives contain documentation and screenshots. Download the APK from **Assets** to install the app.
