<p align="center">
  <strong>English</strong> · <a href="CHANGELOG.es.md">Español</a>
</p>

# bridge by kope changelog

[Home](README.md) · [User manual](MANUAL.md) · [All releases](https://github.com/pavillavic/bridge-by-kope/releases)

## [0.7.0 Alpha](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.7.0-dev) · 2026-12-30

### Added

- Automatic GitHub update checks on app open and manual checks in **Settings → Updates**.
- Release highlights, download size and progress, with options to postpone, cancel or retry.
- Package and signature checks before handing an update to Android for confirmation.

### Changed

- The app appears as **Bridge** in Android’s app list. The in-app logo retains **by kope**.
- **Settings → About** now includes the kope™ credit, copyright notice, freeware terms and third-party notices alongside the DM Sans and scrcpy licenses.

[Update guide](MANUAL.md#update-bridge) · [Screenshots](GALLERY.md#in-app-updates)

## [0.6.0 Alpha](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.6.0-dev)

- **Local ADB** now takes you through **Connection → File → Install**. Once connected, you can browse Downloads and check the destination before installing.
- **Search installers** by name or filter by APK, XAPK, APKM or APKS. Use **Select several** to queue files from the same folder.
- **XAPK selection** uses the filename in the folder view. Android’s document picker can also open an XAPK that a provider labels as ZIP.
- **Connection recovery** looks for the current local ADB port after a failed connection. If the final response is lost, bridge checks the installed package and version before you decide whether to retry.
- **Installation errors** offer actions for the problem at hand, including choosing another file, opening app settings and managing storage.
- **Quick Settings** has an optional **bridge · ADB** shortcut to Installer.
- **App icon** offers Automatic, Light and Dark independently of the in-app theme. The new startup animation draws the initial and moves the full logo into the header.

[Installer guide](MANUAL.md#installer) · [English screenshots](GALLERY.md)

## [0.5.0 Alpha](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.5.0-dev)

- KopeLab is now **bridge by kope**. Install the update over KopeLab to keep your settings and saved pairings.
- Home puts device readings, Control, Installer and Duplicates first. Apps and Stores now sit side by side.
- The glass navigation bar stays in place as you scroll. This update fixes stuttering and flicker during navigation on the Galaxy S21+.
- Installer filters the folder view to APK, APKM, APKS and XAPK files. Ready Local ADB packages have a direct **Install** action.
- Apps and Installer now include a device selector. Check the selected Android before opening app details or starting an installation.
- Files opens on **Send** with nearby sharing and paired devices together. **Copy** and **Folders** remain available for local transfers.
- Advanced keeps device diagnostics and report export. Use Android’s own shortcut for screenshots.

## [0.4.0 Alpha · KopeLab](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.4.0-dev)

- **DeployX Mobile is now KopeLab.** Look for the lime-green “k” on a dark background in your app drawer. The new launch animation moves the KopeLab name into the header.
- **First launch** lets you choose Basic use, Local ADB or Another Android. You can skip setup and return to it from Settings. Each tool asks for access when you use it.
- **Home** shows battery, RAM and storage trends above Control, Installer and Duplicates. Tap the readings to open Monitor or the phone name to open Devices. Apps, Monitor, Devices and Advanced sit above the Files, Stores and Activity shortcuts.
- **Control** brings the screen mirroring, virtual display, two-device and USB OTG menus together. On Samsung phones, you can also open the DeX tools here.
- **Installer** groups Android, Local ADB and Termux in one panel. If Android needs permission, use **Review permission** and return to your queue. **Apps** now links directly to Installer and Stores.
- **Advanced** opens with Screenshot and Diagnostics. You can also find KopeLab logcat, Connections and ADB tools there.
- **Navigation** uses sliding selections and animated panels. Tap the back arrow to return one step or the KopeLab logo to go home. Open Info or Settings inside a tool to get help or switch themes while keeping your place.
- **Appearance** adds the Onyx palette, DM Sans and a system theme option alongside Light and Dark. KopeLab follows your device language by default and offers eight languages in Settings.
- **Exports** use the KopeLab name for monitor data, reports and logs. The recording folder is now `Movies/KopeLab`.
