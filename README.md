<p align="center">
  <strong>English</strong> · <a href="README.es.md">Español</a>
</p>

<picture>
  <source media="(max-width: 600px)" srcset="images/brand/bridge-mobile.jpg">
  <img width="100%" src="images/brand/bridge-cover.jpg" alt="bridge by kope — Mirror screens, install apps and manage devices from your phone.">
</picture>

<p align="center">
  <a href="https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk"><img src="images/brand/download-apk.svg" width="213" alt="Download APK"></a>
</p>

<p align="center">
  <img alt="Version 0.7.0" height="23" src="images/brand/badges/version.svg"> <img alt="Platform Android 11+" height="23" src="images/brand/badges/platform.svg"> <img alt="APK 45.3 MB" height="23" src="images/brand/badges/apk.svg"> <img alt="License Freeware" height="23" src="images/brand/badges/license.svg"> <img alt="Status Alpha" height="23" src="images/brand/badges/status.svg"> <img alt="Languages 8" height="23" src="images/brand/badges/languages.svg">
</p>

<p align="center">
  <a href="GALLERY.md">Screenshots</a> · <a href="MANUAL.md">User manual</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.7.0-dev">Release notes</a>
</p>

**Bridge** brings scrcpy and ADB to your Android phone. Mirror and control another Android, install app packages, send files and inspect device performance. Find it in your app list as **Bridge**.

**Updating from 0.6.0 or earlier?** [Download the APK](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) once and choose **Update** in Android. Starting with 0.7.0, Bridge can [check GitHub for updates](MANUAL.md#update-bridge) when you open the app.

[Quick start](#quick-start) · [Remote control](#screen-mirroring-and-remote-control) · [Local ADB](MANUAL.md#install-on-this-phone-with-local-adb) · [All features](#feature-directory) · [SHA-256](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/SHA256SUMS.txt) · [DeployX for Windows](https://github.com/pavillavic/DeployX)

## Screenshots

*English interface with sample device, package and update data.*

| **Home**<br><a href="images/0.7.0/home.png"><img src="images/0.7.0/home.png" width="238" alt="Home"></a> | **Control**<br><a href="images/0.7.0/screen.png"><img src="images/0.7.0/screen.png" width="238" alt="Control"></a> | **Installer**<br><a href="images/0.7.0/downloads.png"><img src="images/0.7.0/downloads.png" width="238" alt="Installer"></a> |
| :---: | :---: | :---: |
| **Monitor**<br><a href="images/0.7.0/monitor.png"><img src="images/0.7.0/monitor.png" width="238" alt="Monitor"></a> | **File transfers**<br><a href="images/0.7.0/files.png"><img src="images/0.7.0/files.png" width="238" alt="File transfers"></a> | **Updates**<br><a href="images/0.7.0/update.png"><img src="images/0.7.0/update.png" width="238" alt="Updates"></a> |

[Browse all 39 screenshots](GALLERY.md) · [Installer guide](MANUAL.md#installer) · [Change the app icon](MANUAL.md#settings-permissions-and-help)

## Quick start

1. Install [**bridge-by-kope-0.7.0-dev.apk**](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) on Android 11 or later. Open **Bridge** and choose a connection method or tap **Skip for now**.
2. Open **Installer** and check the destination. To install with Android, select **Android → Choose file**, pick a package and review it. Grant installation permission if prompted, then confirm in Android.
3. To use ADB on this phone, choose **Local ADB**. [Pair this phone](#wireless-adb) the first time. Once connected, select an installer in **Downloads**, check the package and tap **Install**.

## Screen mirroring and remote control

Open **Control → Screen mirroring → Device 1** to set up another Android over Wi-Fi. For a cable, use **Control → Connect by USB OTG**. Mirroring starts in view-only mode. Turn on **Allow touch and keyboard** before connecting to use gestures, type text and navigate the other device from bridge by kope.

[Pair another Android](MANUAL.md#pair-another-android-over-wi-fi) · [Viewer controls](MANUAL.md#view-and-control-the-other-screen) · [Video and audio](MANUAL.md#video-quality-audio-and-recording) · [Virtual display and Multiview](MANUAL.md#virtual-display-and-multiview)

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
| [Installer](MANUAL.md#installer) | Choose a device and method. Search by name, filter APK, XAPK, APKM and APKS, and queue up to 20 files. Inspect splits, install, check a pending result, retry or remove items. |
| [Duplicates](MANUAL.md#duplicates) | Scan a folder recursively, verify identical files, review paths and space, choose copies to keep, select extras, move eligible media to trash or confirm permanent deletion. |
| [Apps and stores](MANUAL.md#apps-and-stores) | Select this phone or a [paired Android](MANUAL.md#manage-apps-on-another-android). Search and filter apps, inspect permissions, open apps or their settings, request uninstall, export APK or APKS and browse six store catalogs. |
| [Monitor](MANUAL.md#monitor) | Graph CPU, GPU, RAM, battery, storage, network, processes and temperatures. Inspect individual cores and sensors, search and sort processes, adjust timing, pause, resume, compact cards and export CSV data. |
| [Files](MANUAL.md#files) | [Send files](MANUAL.md#send-to-another-device) through Android sharing or choose a paired device. Copy a file or a batch, swap folders, navigate subfolders, show hidden files, refresh, select or clear files, skip existing names and stop a transfer. |
| [Diagnostics](MANUAL.md#diagnostics) | Review device and system details and save a text report. |
| [Activity and logs](MANUAL.md#activity-and-logs) | Review and clear session activity. Pause, refresh, search and export bridge by kope logs. Read, filter and clear a system log snapshot through ADB. |
| [First launch and Home](MANUAL.md#first-launch-and-home) | Choose Basic use, Local ADB or Another Android, skip setup, check live device readings, navigate back or jump Home and open help inside a tool. |
| [In-app updates](MANUAL.md#update-bridge) | Check GitHub automatically or on demand, review changes, download or cancel an update and confirm installation in Android. |
| [Settings, permissions and help](MANUAL.md#settings-permissions-and-help) | Choose the interface theme, app icon and language separately. Add the Installer shortcut, review access, open guides, read the copyright notice and offline licenses, revisit setup or replay launch. |
| [ADB operation reference](MANUAL.md#adb-operation-reference) | Look up the Android services and commands behind pairing, display settings, shell, port forwarding, app installation, logs, performance readings and scrcpy sessions. |

## Wireless ADB

For tools on this phone, pair through **Devices**. To pair a different phone, use [Control](MANUAL.md#pair-another-android-over-wi-fi). Local pairing is optional. It enables installation through ADB on the primary profile and device-wide CPU readings.

1. Connect to a trusted Wi-Fi network. Open **Devices** and Android Settings side by side. Go to **Developer options → Wireless debugging**.
2. Select **Pair device with pairing code** and keep the dialog open. In bridge by kope, tap **Detect port** or enter the digits after the colon. Enter the six-digit code from the same dialog and tap **Pair**.
3. Wait for **ADB connected**. For manual reconnection, use the port on the main Wireless debugging screen. It can differ from the pairing port. Turn off wireless debugging when you finish.

## Compatibility and languages

The interface follows your device language by default. Settings offers English, Spanish, French, German, Brazilian Portuguese, Simplified Chinese, Japanese and Russian.

- Installer accepts APK files and compatible XAPK, APKM and APKS packages. Split packages require a base APK and matching parts. Encrypted archives and complex APKS indexes such as `toc.pb` are unsupported.
- Monitor shows which readings are available on your phone. You can export a CSV sample or save the history.
- Duplicates compares files in a folder and its subfolders. Review the copy you want to keep before confirming removal.

## Privacy and distribution

By default, Bridge contacts GitHub to check for new releases when you open the app. Turn off **Settings → Updates → Check when bridge opens** to check manually. Bridge downloads an update only when you choose **Update now**.

Local ADB lists installers in Downloads on the connected phone. For other folders or files, choose what to share through Android’s picker. If the final reply is lost, bridge saves the package ID, version code and whether expansion files are involved for the next check. Pairing codes are temporary. Store links open in your browser. Review exported reports before sharing them. Keep pairing codes, device identifiers and private logs out of public issues.

Bridge is free to use. Its source code is private. GitHub’s automatic archives contain documentation and screenshots. Download the APK from **Assets** to install the app.

---

<p align="center">
  A <strong>kope™</strong> app<br>
  D. R. © 2026 Pablo Villavicencio
</p>

<p align="center">
  <a href="FREEWARE.txt">Freeware terms</a> · <a href="THIRD-PARTY-NOTICES.txt">Third-party notices</a>
</p>
