<p align="center">
  <strong>English</strong> · <a href="MANUAL.es.md">Español</a>
</p>

# bridge by kope user manual

**Android 11+ · Alpha 0.7.0** · [Download the APK](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) · [All 39 screenshots](GALLERY.md) · [Home](README.md) · [Changelog](CHANGELOG.md)

[First launch and Home](#first-launch-and-home) · [Update Bridge](#update-bridge) · [Screen mirroring and remote control](#screen-mirroring-and-remote-control) · [ADB and Platform Tools](#adb-and-platform-tools) · [Samsung DeX and secondary displays](#samsung-dex-and-secondary-displays) · [Installer](#installer) · [Duplicates](#duplicates) · [Apps and stores](#apps-and-stores) · [Monitor](#monitor) · [Files](#files) · [Diagnostics](#diagnostics) · [Activity and logs](#activity-and-logs) · [Settings, permissions and help](#settings-permissions-and-help) · [ADB operation reference](#adb-operation-reference)

### Choose a connection

| I want to… | Start here | What you need |
| --- | --- | --- |
| See or control another Android over Wi-Fi | [Control → Screen mirroring](#pair-another-android-over-wi-fi) | Both devices on the same private network and wireless debugging on the other Android |
| See or control another Android over a cable | [Control → Connect by USB OTG](#connect-by-usb-otg) | USB host support on the viewer, a data cable and USB debugging on the other phone |
| Work with two remote devices | [Control → Two devices](#virtual-display-and-multiview) | Two separately paired Wi-Fi devices |
| Use ADB on the phone in my hand | [Devices → Wireless debugging](#pair-this-phone-with-local-adb) | Wi-Fi and a one-time pairing with bridge by kope on this phone |
| Install through ADB on this phone | [Installer → Local ADB](#install-on-this-phone-with-local-adb) | Primary profile, Wi-Fi and a local pairing |
| Install from storage | [Installer → Android](#select-and-check-packages) | Access to the selected package and Android’s installation permission |
| Use a Termux pairing to install an app | [Installer → Termux](#choose-the-installation-method) | Termux, its Android tools package and command access for bridge by kope |
| Use a connected monitor or TV | [Samsung DeX and secondary displays](#samsung-dex-and-secondary-displays) | An active display that Android allows apps to use |
| Manage apps on another Android | [Apps → Choose device](#manage-apps-on-another-android) | A paired Android or authorized USB device |
| Send photos or documents | [Files → Send](#send-to-another-device) | Android sharing or a paired device |

## First launch and Home

Look for **Bridge** in your app list. The full **bridge by kope** logo appears inside the app.

- **Welcome.** The lime “b” forms first. The rest of the name slides into place and the logo moves into the header. Tap during startup to skip the animation. On the welcome screen, use the sun or moon to switch the theme and the globe to choose a language.
- **Get started** opens three choices. **Basic use → Go to home** opens the local tools. **Local ADB → Connect ADB** opens this phone’s wireless debugging setup. **Another Android → Control** opens the remote device tools. **Skip for now** dismisses setup. Reopen it from **Settings → First launch**.
- **Device row.** Read the phone name, profile and Local or ADB status. Tap the row to open Devices. Select **Another Android** there for Control or **Connect by USB OTG** for the cable setup.
- **Readings.** The battery, RAM and storage cards show recent trends. Tap this area to open Monitor. A dash means a value is unavailable.
- **Main shortcuts.** Below the device readings, open Control, Installer or Duplicates. Scroll down for Apps and Stores, Devices and Advanced, then Files and Activity.
- **Navigation.** The main navigation bar offers Home, Control, Install and Apps. In the Local ADB installer, the bottom button shows the action for the current step. Tap the header logo to return Home. Tap **Search tools** to find another tool. Use Back to return one step. In Settings, turn off **Liquid glass navigation** for a solid background.
- **Header shortcuts.** On Home, tap the information icon for Info or the gear for Settings. Inside a tool, these icons open a help or settings panel. Tap **Close** to return to your task.

## Update Bridge

**Coming from 0.6.0 or earlier.** Download [the 0.7.0 APK](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/bridge-by-kope-0.7.0-dev.apk) on the phone, open it and choose **Update**. If Android asks, allow the app you used to open the file to install apps. You can keep the existing installation. Open **Bridge** once the update finishes.

### Check for a new version

- **Automatic.** Bridge checks the latest public GitHub release when you open or return to the app. If a newer version is available, the prompt waits until the opening animation finishes and Home is free. An unsuccessful automatic check stays out of the way.
- **Manual.** Open **Settings → Updates → Check for updates**. The card shows your version and the result. Turn off **Check when bridge opens** to stop automatic checks. Manual checks still work.
- **Later.** Dismiss the prompt to keep using Bridge. Choose **View update** in Settings to return to the offer. You may see it again when you reopen the app.

### Download and confirm

1. Review the changes, version and download size. Select **Update now** to continue.
2. If asked, tap **Open settings**, allow Bridge to install apps and return to Bridge.
3. Follow the progress in the app. Tap **Cancel** during the download to stop it. The APK is stored temporarily in the app’s private cache.
4. Bridge checks the file size, SHA-256 digest, package ID, version, build number and signing certificate. Confirm the update when Android asks.

**If something goes wrong.** If GitHub is unavailable, check your connection and try again later. For a failed download, also check free space. If verification fails, Bridge stops before installation. Check the release again and retry with a fresh download. If Android closes the installer, open **Settings → About** to see the installed version.

[See the updater in both themes](GALLERY.md#in-app-updates) · [Release notes](https://github.com/pavillavic/bridge-by-kope/releases/tag/v0.7.0-dev) · [SHA-256](https://github.com/pavillavic/bridge-by-kope/releases/download/v0.7.0-dev/SHA256SUMS.txt)

## Screen mirroring and remote control

**Home → Control → Screen mirroring** opens the Android-to-Android viewer powered by **scrcpy 5.1**. The phone running bridge by kope is the viewer. The other Android device is the one whose screen you want to see or control. Use a device you own or have permission to operate.

### Pair another Android over Wi-Fi

1. Put both devices on the same private Wi-Fi network. Unlock the other Android 11+ device and open **Developer options → Wireless debugging** on it.
2. Open **Control → Screen mirroring → Device 1** in bridge by kope. On the other device, select **Pair device with pairing code** and keep the dialog open.
3. Enter the other device’s private IPv4 address, its pairing port and its six-digit code in their separate fields. Include the dots in the address. Enter only digits in the two other fields. Tap **Pair device**. You can cancel a pending attempt.
4. Return to the main **Wireless debugging** page on the other device. Enter the **Connection port** displayed next to its IP address. The pairing dialog uses a different port.
5. Choose the video profile and any input, audio or recording options. Tap **Connect**. For a new pairing, compare the number in bridge by kope with the bridge by kope notification on the other device. Tap **The numbers match** within 60 seconds, only if they agree. Disconnect if you cannot confirm the number.

**Saved devices.** Each device tab has its own destination and credentials. Use **Reconnect** to return to a saved device. Update the connection port if Android assigns a new one. Choose **Pair again** if the address or identity changes. **Use paired device** returns to the saved connection from the pairing form. **Forget here** clears that tab’s saved destination. To revoke access on the other device, forget the corresponding pairing in Android’s wireless debugging settings.

*English interface · Sample pairing and connection details*

| **Screen mirroring**<br><a href="images/0.7.0/pairing.png"><img src="images/0.7.0/pairing.png" width="240" alt="Pair another Android over Wi-Fi or select USB OTG"></a> | **Remote control**<br><a href="images/0.7.0/remote-control.png"><img src="images/0.7.0/remote-control.png" width="240" alt="Video profiles and switches for touch and keyboard, audio, recording and virtual display"></a> |
| :---: | :---: |

**If pairing is unavailable**, check that the address belongs to a different device on the private network. bridge by kope accepts private IPv4 addresses and ports from 1024 to 65535. For example, if the dialog shows `192.168.2.20:41234`, enter `192.168.2.20` in the address field and `41234` in the pairing port field. Use the current code from that same dialog. After pairing, switch to the port on the main wireless debugging page.

### View and control the other screen

| Control | How to use it |
| --- | --- |
| View only | Leave **Allow touch and keyboard** off for ordinary screen mirroring. The viewer fits the video to the available space and follows changes in screen size and rotation. |
| Touch | Turn on **Allow touch and keyboard** before connecting. Tap the displayed screen to send a tap. Hold a finger in place for a long press. |
| Gestures | Drag to move an item, swipe to scroll or change pages, and use more than one finger for gestures such as pinch and zoom in supported apps. |
| Navigation | Use **Back**, **Home** and **Recent apps** in the viewer’s control strip. These buttons target the remote Android. |
| Volume | Use **Volume −** and **Volume +** for the other device. Scroll the control strip sideways to find additional buttons. |
| Text | Focus a field on the other screen, tap **Keyboard**, type a single line and choose **Send** or **Cancel**. Each entry allows up to 300 UTF-8 bytes. Character support depends on the remote keyboard mapping. |
| Editing | Use **Enter** to send the Enter key and **Backspace** to delete the preceding character. |
| Session status | The viewer indicates when it is connecting, waiting for confirmation, starting, displaying video or recording. Audio and recording errors appear separately. |
| End a session | Tap **Disconnect** in the viewer. Closing the viewer ends its sessions. Leaving bridge by kope in the background stops screen sharing. |

### Video quality, audio and recording

In the paired device panel, scroll sideways through **Video quality** to see all three H.264 profiles. Sizes are limits on the longer side of the image. Actual frame rate depends on the devices and connection.

| Profile | Longest side | Frame rate limit | Video bitrate |
| --- | ---: | ---: | ---: |
| Low | 720 px | 30 fps | 2 Mbps |
| Standard, selected by default | 1080 px | 30 fps | 5 Mbps |
| High | 1920 px | 60 fps | 10 Mbps |

- **Play remote audio here** routes the other device’s output to the viewer using 48 kHz, 16-bit stereo PCM. Playback on the other device may go silent. Android and individual apps can restrict audio capture.
- **Record video without sound** saves video-only MP4 clips on the viewing phone in `Movies/bridge`. The viewer shows a recording indicator. A rotation or encoder restart starts a new clip. Disconnect to finish saving the current clip.
- **Session privacy.** The viewer requests Android’s secure-window protection. Automatic clipboard synchronization is off. The bundled server runs temporarily on the other device. Open the **scrcpy 5.1** credit in the connection screen to read its license.

### Virtual display and Multiview

- **Control → Virtual display (experimental)** opens the connection form with a separate remote display selected. You can also switch on **Virtual display** in a device’s options. It requests a 1280 × 720 desktop at 240 dpi with input enabled. The remote system needs a launcher that can run on a secondary display.
- **Control → Two devices** opens the two-device setup. Configure **Device 1** and **Device 2** with different addresses. Choose quality, touch, audio, recording and display options separately for each device.
- **Multiview · Connect both** appears when both devices are ready. Confirm each session separately. Portrait stacks the two views and landscape places them side by side. Each pane has its own controls and **Disconnect** button. Use **Reconnect** in a stopped pane to retry that device while the other session stays open. Close the viewer to end both sessions.

### Connect by USB OTG

1. Open **Control → Connect by USB OTG**, the USB shortcut in **Devices**, or the USB panel in **Screen mirroring**. Use a viewer with USB host support and a data cable. Unlock the other phone and enable USB debugging on it.
2. Tap **Refresh USB list**, select the Android device and tap **Request USB access**. Grant Android’s permission for that device. USB uses a separate ADB authorization from the Wi-Fi tabs.
3. Choose video quality, touch and keyboard access, audio playback, silent recording or virtual display. Tap **Start USB connection**. Accept the debugging prompt on the other device after checking the request.
4. Use **Disconnect** before unplugging. If the cable comes loose, reconnect it, refresh the list and select the device again. **Hide USB options** collapses the panel.

## ADB and Platform Tools

bridge by kope includes an ADB client for Android. **Devices** connects to this phone, **Control** connects to another Android, and **Installer → Termux** uses Termux’s own Android tools. The sections below list the ADB operations exposed by bridge by kope 0.7.0. The terminal accepts Android shell commands on the connected phone.

### Pair this phone with local ADB

1. Open **Devices** from Home or tap the phone name. Check the device, model, Android version, current or work profile and connection status. **Advanced → Connections** opens the same page.
2. Tap **Developer options**. Connect to Wi-Fi and turn on **Wireless debugging**. Open Settings and bridge by kope side by side so the pairing dialog stays open.
3. Select **Pair device with pairing code** in Android. In bridge by kope, tap **Detect port** or enter the digits after the colon in that dialog. Enter the six-digit code, including any leading zero, and tap **Pair**. The code is temporary.
4. If you have already paired, choose **Already paired**. Detect or type the **Connection port** from the main wireless debugging page and tap **Connect**. Use **Pair again** to return to first-time setup.
5. Check for **ADB connected**. bridge by kope checks that the connection leads back to this phone. Tap **Open Monitor** to inspect device-wide readings.

| Action | What it does |
| --- | --- |
| Connect automatically | Searches for the local ADB service when you open or return to bridge by kope and retries after a dropped connection. |
| Detect port | Looks for the pairing or connection service that matches the current step. If discovery fails, enter the port from the corresponding Android screen. |
| Recover a connection | Check Wi-Fi, the open dialog and the port. A fresh pairing dialog changes the code and may change the port. Messages distinguish a closed port, timeout, rejected connection and identity errors. |
| Disconnect | Ends local ADB and pauses automatic reconnection. Turn **Connect automatically** back on to resume it. |
| Revoke authorization | In Android’s **Wireless debugging → Paired devices**, forget the bridge by kope entry. A pairing created before the rename may still say DeployX Mobile. |

### Advanced ADB

Open **Advanced → ADB tools**. Connect local ADB in **Devices** to access system readings, System Logcat and Local ADB controls.

| Tool | Steps and result |
| --- | --- |
| Screen and system | Tap **Read settings**. Read the default resolution and density, any custom values, the active user ID, user and profile IDs, wireless debugging status and battery saver status. Tap again to refresh. |
| System Logcat | Choose **Read system log** for up to 100 recent entries from Android’s system buffer. Search the snapshot, toggle **Warnings and errors only**, then use **Refresh** or **Clear and close**. Closing clears the local copy. |
| Resolution and density | In **Local ADB controls**, tap **Read settings**. Enter width in pixels and density in dpi. bridge by kope calculates the height to preserve the original aspect ratio and displays the proposed dimensions. |
| Preview and keep | Choose **Preview for 20 s**, review the change and confirm. The whole phone display changes. Select **Keep changes** to accept it or **Undo** to go back. If the timer expires, bridge by kope requests the previous settings. |
| Restore Android defaults | Choose this action to remove custom resolution and density overrides. Review the defaults and confirm the preview. |
| Local TCP forwarding | In **Local ADB controls**, enter two different ports from 1024 to 65535. Tap **Connect** to forward from the listening port on 127.0.0.1 to the destination port on the same phone. Review the active mapping. **Disconnect** stops it. Leaving the screen also closes it. |
| ADB terminal | Enter one line of up to 2,048 UTF-8 bytes, such as `wm size`. Tap **Review**, check the command and choose **Run** or **Cancel**. Read up to 128 KiB of output for up to 15 seconds. Scroll through the output or select text to copy it. Closing clears the output. A command can continue running on Android. |
| Restart phone | Save your work and stop active forwarding. Choose **Restart phone** and review the confirmation. Confirm to request a reboot of this phone or cancel to stay connected. |
| Secondary displays | Inspect available displays, open display settings or choose an app to launch on a selected display. See the Samsung DeX section below. |

### Where the other ADB operations live

| Operation | Where to find it |
| --- | --- |
| Single APK and split-package installation | **Installer → Local ADB** creates an Android package session, transfers the selected parts, commits the session and checks the installed version for user 0. Failed, uncommitted sessions are abandoned. |
| Expansion files | **Installer** checks compatible XAPK manifests and OBB destinations. Local ADB handles the separate data-copy step and reports its result. |
| Termux connection and installation | **Installer → Termux** uses its separately paired ADB client, checks the connection and active user, transfers and checks the package, then returns the installation result. |
| CPU, memory, graphics, thermal sensors and processes | **Monitor** adds system readings and a searchable process list when local ADB and the device provide them. |
| Remote pairing, server transfer and streaming | **Control** manages Wi-Fi pairing or USB authorization, transfers the bundled scrcpy server and opens the video, audio and input channels selected for each session. |

## Samsung DeX and secondary displays

- On Samsung devices, open **Control → Samsung DeX** or **Advanced → Samsung DeX**. Check whether One UI reports DeX as off, active, running on this device or running on an external display. An unavailable status means Android did not return a mode.
- **Open DeX settings** follows the available Samsung shortcut. If it opens **Connected devices**, select **Samsung DeX** there. If Android opens general settings, search for DeX. Start or stop DeX from Samsung’s Quick settings panel.
- **Secondary displays** lists the name, display ID and resolution of each available public presentation display. The list updates as displays connect and disconnect. **Display settings** opens Android’s display preferences.
- **Open an app here** opens a picker for the selected display. Search by app name or package, select an enabled app or cancel. Android decides whether it can open or move the app there.
- **Open bridge by kope on this display** opens the bridge by kope desktop launcher on the chosen display. Use **Open an app here** in the launcher or **Close** to dismiss it. Disconnecting that display closes its launcher.

*English interface · Sample device data*

| **Samsung DeX**<br><a href="images/0.7.0/dex.png"><img src="images/0.7.0/dex.png" width="240" alt="Samsung DeX settings and secondary display controls"></a> | **Advanced ADB**<br><a href="images/0.7.0/adb-tools.png"><img src="images/0.7.0/adb-tools.png" width="240" alt="Local ADB connection instructions and secondary displays"></a> |
| :---: | :---: |

## Installer

Open **Home → Installer** or tap **Install** in the navigation bar. Check the method and destination first. bridge remembers your last method on this phone. If you see the **Local ADB** button at the top, tap it to switch to **Android** or **Termux**, or to pick a different device.

### Install on this phone with Local ADB

1. **Connection.** Select **Local ADB** on the primary profile. If this is your first time, open **Manual connection** for [pairing instructions](#pair-this-phone-with-local-adb). Use the pairing port and six-digit code from the same dialog. Once paired, leave **Connect automatically** on to let bridge find the current connection port.
2. **File.** Once connected, Installer opens **Downloads**. Type part of a filename in **Search installers** or choose **APK**, **XAPK**, **APKM** or **APKS**. Tap **All** to clear the format filter. Use the refresh arrow if a download just finished.
3. **Install.** Tap a file to prepare it. Check the destination, package ID, version code, size and number of APK parts. Tap **Install** once to submit it. Installing can update an existing app. Keep bridge open while the queue runs.

| **Local ADB**<br><a href="images/0.7.0/install.png"><img src="images/0.7.0/install.png" width="240" alt="Local ADB"></a> | **Installer files**<br><a href="images/0.7.0/downloads.png"><img src="images/0.7.0/downloads.png" width="240" alt="Installer files"></a> |
| :---: | :---: |
| **Multiple selection**<br><a href="images/0.7.0/multiple.png"><img src="images/0.7.0/multiple.png" width="240" alt="Multiple selection"></a> | **Ready to install**<br><a href="images/0.7.0/review.png"><img src="images/0.7.0/review.png" width="240" alt="Ready to install"></a> |

**Already paired?** Tap **Open wireless debugging**, turn it on in Android and return to bridge. If necessary, tap **Already on? Retry**. For manual reconnection, use the connection port on the main Wireless debugging screen. The pairing dialog shows a different port.

### Select and check packages

- **Select several** lets you mark more than one file. Tap **Add files** to bring them into the queue. You can prepare up to 20 files. For a batch, check the number on **Install**. You can also install an individual ready item.
- **Change folder** opens Android’s folder picker. Choose a folder and allow access. The in-app list shows folders and supported installer filenames. Use **Parent folder** to return to the parent or **Downloads** to return to the local list when available.
- **Can’t find your file? → Browse with Android** opens the system picker. An XAPK may have a ZIP icon. Select it if the actual filename ends in `.xapk`. The system picker may also list other file types. bridge checks the filename before adding it to the queue.
- With **Android**, **Termux** or a remote target, start with **Choose file**. If you see **Review installation**, confirm the device, method and selected packages before proceeding. Android may ask for permission or confirmation.
- For **another Android**, select the device row and choose a paired Wi-Fi device or an authorized USB device. Check **Remote ADB · Primary profile** before sending files. Select **This phone** to return to the local methods.

| Format | What to select |
| --- | --- |
| APK | One standalone Android package. Android checks the signed app before installation. |
| APKM | A compatible archive with a single base APK and its matching splits. |
| APKS | A compatible APK set, including sets exported by bridge by kope. Choose a single device variant. Complex split indexes such as `toc.pb` are unsupported. |
| XAPK | A compatible package with matching APK parts. A split index can omit the base when Android identifies it in the package. For expansion files, the XAPK must include a matching manifest. Select **Local ADB** when the review lists OBB files. |

**Package checks.** bridge by kope checks the container, entry names, base APK, duplicate parts, package IDs, versions and signing information. It selects recognized CPU architecture, screen density and language splits for the selected device. Keep one version of an app per installation batch. Each package set can contain up to 128 APKs and two OBB files within a 2 GiB limit. Free space can reduce the effective limit. Encrypted archives and ambiguous variants cannot be installed.

### Choose the installation method

| Method | Steps |
| --- | --- |
| Android | Tap **Review permission** if prompted. Allow bridge by kope to install unknown apps in Android settings. Return to the retained queue and confirm each system installation prompt. |
| Local ADB | Use the primary Android profile, user 0. Use **Manual connection** or **Devices** for pairing. Check the queue before tapping **Install**. |
| Remote ADB | Choose the other Android, verify its name and use its primary profile. For XAPK packages with expansion files, use Local ADB on the destination phone. |
| Termux | Use the primary profile and a Termux installation with Android tools and command-result support. Follow the setup below. Termux uses its own ADB pairing. |

**Termux setup**

1. Select **Termux**. Use **Open Termux** if available. In Termux, install the Android tools package with `pkg install android-tools` if needed.
2. Enable **Wireless debugging**. To pair Termux for the first time, open Android’s pairing dialog alongside Termux. Run `adb pair 127.0.0.1:PAIRING_PORT` with the port shown in that dialog and enter the pairing code when asked.
3. Termux must accept external commands. Enable `allow-external-apps=true` in `~/.termux/termux.properties` and apply it with `termux-reload-settings`. Grant command access only to apps you trust.
4. In bridge by kope, choose **Authorize bridge by kope in Termux**. **App settings** lets you review or revoke that Android permission.
5. Leave **Connection port** blank for automatic detection or enter the port from the main wireless debugging page. Review and confirm the install. Keep bridge by kope open while Termux reports the result.

### Manage the queue and recover from errors

The queue stops when an item fails. Completed items stay installed. Check the message on the affected row before continuing.

| What you see | What to do |
| --- | --- |
| File missing or unreadable | Try **Read again**. If the file moved or its permission expired, use **Choose another file** to replace that row. |
| The signature differs or a newer version is installed | Open **App settings** to check the installed app. Obtain an update from the original source that matches the installed signature and version requirements. |
| Storage is low | Select **Manage storage**. Free space for the package and extracted files, then return to Installer. |
| Incompatible CPU, Android version or missing APK parts | Choose a complete package built for the destination. Include the matching base and splits. |
| Connection lost before the final answer | Use **Reconnect and check**. When bridge has a pending local confirmation, it checks the package ID and version for the primary profile. **Check installed version** runs the check again. If the version is already present, you can leave it installed. If it is missing, review the selection and tap **Install** when ready. |
| Unresolved status | **Dismiss without checking** clears the pending check. Verify the app in Android before retrying. **Retry** on a Local ADB row starts another attempt directly. |
| Expansion data | Verify OBB data separately. A version match confirms the app version only. Existing OBB files are preserved. |
| Remove or stop | Use the **×** or **Remove** to remove a queue entry. **Cancel operation** stops the current work. |

| **Signature mismatch**<br><a href="images/0.7.0/conflict.png"><img src="images/0.7.0/conflict.png" width="240" alt="Signature mismatch"></a> | **Android installer**<br><a href="images/0.7.0/android.png"><img src="images/0.7.0/android.png" width="240" alt="Android installer"></a> |
| :---: | :---: |

### Add the Installer shortcut

Open **Settings → Appearance → Add installer to Quick Settings**, or use the same action on the connection screen. Approve the system prompt when offered. You can also edit the Quick Settings panel and drag **bridge · ADB** into the active area. Tap the tile to open Installer. The wireless debugging switch remains in Android Settings.

## Duplicates

1. Open **Home → Duplicates → Choose folder**. Grant Android access to the folder. Use **Change folder** to switch locations.
2. Tap **Scan folder** and confirm the selected path. The scan includes subfolders and checks up to 10,000 entries. **Stop** interrupts the scan. If the limit is reached, choose a smaller folder.
3. Follow the counts for entries checked, comparisons and verification. bridge by kope groups files by size, compares their contents and verifies matches. Read any partial-results message for inaccessible files or incomplete folders.
4. Review the file count, group count, individual paths and size per file. Select the copies to remove or use **Select all except the first in each group**. **Clear selection** starts over. Leave at least one verified copy in every group. Files whose identity cannot be verified may be read-only.
5. Check the selected count and estimated space. Tap **Review selection** to compare the paths to keep and remove. Choose **Cancel** to revise the selection.

| Removal option | Result |
| --- | --- |
| Move to trash | Requests Android’s trash dialog for eligible media, up to 2,000 selected items per request. Confirm or cancel in Android. Space becomes available when the trash is emptied. |
| Delete permanently | Review the second confirmation. This bypasses the trash. bridge by kope checks each copy again before removal and skips changed or inaccessible files. |
| Stop and review | Use **Stop** during a cancellable operation. Review deleted and skipped counts and bytes removed. Scan again after stopping or completing a trash request to refresh the folder. |

## Apps and stores

### Manage apps on another Android

1. Open **Apps → Choose device**. Select a saved Android, connect another Android via Wi-Fi or authorize a USB OTG connection.
2. Check the device name. Choose user or system apps, refresh the list and use **Find package** to narrow the results.
3. Select a package to open it or view its Android settings on the selected device. For a user app, check both the package and the device before confirming uninstall. Uninstalling deletes the app’s data on that device.
4. Switch back to this phone to work with local apps.

### Manage apps on this phone

**Home → Apps** lists apps visible to Android’s launcher in the current profile. Tap a result to open its details.

| Action | Steps |
| --- | --- |
| Find an app | Search by name or package ID. Choose **All**, **User**, **System** or **Disabled**. Check the matching result count and disabled labels. |
| Inspect an app | Read the package ID, packaging information and requested permissions. These are the permissions the app declares. |
| Launch or manage | Tap **Open** to launch an eligible app, **App settings** to open its Android settings page, or **Close** to dismiss the details. |
| Export APK | For a single package, choose **Export APK** and pick a destination with Android’s file picker. The export contains the installer only. |
| Export APKS | For a split installation, choose **Export APKS** to save the base and installed splits for this device. Private app data stays on the phone. Follow the progress or cancel and check the destination for an incomplete file. |
| Uninstall | For an eligible user app, choose **Uninstall**. Review and confirm or cancel Android’s removal prompt. |
| Shortcuts | Use **Stores** to browse catalogs or **Installer** to select a package from storage. |

**Home → Stores** lists the following six catalogs. Each entry displays its domain and opens in the browser. Check the source and package before downloading. Return to **Installer** to choose a downloaded file.

| Catalog | Destination |
| --- | --- |
| APKPure | apkpure.com |
| APKMirror | www.apkmirror.com |
| F-Droid | f-droid.org |
| IzzyOnDroid | apt.izzysoft.de |
| Uptodown | www.uptodown.com/android |
| APKCombo | apkcombo.com |

## Monitor

Tap the battery, RAM or storage readings on Home, find **Monitor** through **Search tools**, or use **Open Monitor** in Devices. Select a component to change the main chart. Tap **View details** for the selected component’s readings and explanation. **Close** returns to the chart.

### Charts and sampling

- **Time window.** Select **1 min**, **5 min**, **15 min** or **60 min**. Monitor retains up to one hour of samples while the page stays open.
- **Options → Reading interval.** Choose 1, 2 or 5 seconds. The initial interval is 2 seconds. Some sensors update more slowly. Rate calculations need consecutive readings.
- **Pause** freezes sampling. Choose **Resume** in Options or **Resume readings** on the page. **Done** closes Options.
- **Compact** reduces the height of the component cards. **Expand** brings back the larger cards and mini charts.
- **Connect ADB** opens Devices for phone-wide data. If the connection drops, use **Reconnect**. Check the scope under each value. Availability depends on Android, the device and its drivers.

### Component details

| Component | Readings and actions |
| --- | --- |
| CPU | View bridge by kope’s CPU use and available core count. With device-wide readings, inspect total use, individual core graphs, current frequencies, available minimum and maximum frequencies, and the CPU temperature sensor. |
| GPU | Inspect graphics model, activity, frequency, frequency history and temperature where reported. |
| Memory (RAM) | Check used, available and total RAM, file cache history, physical RAM occupied by ZRAM and the original uncompressed size of the data in ZRAM. |
| Battery | Read charge percentage, charging state, temperature, voltage, net current and estimated net power. Positive current indicates charging. |
| Storage | Compare used, available and total space on Android’s data volume. This volume can be smaller than the phone’s advertised capacity. |
| Network | Check the active connection, including Wi-Fi, cellular, Ethernet or VPN. Review download and upload speeds and total bytes received and sent across interfaces since restart. |
| Processes | View bridge by kope’s proportional memory use and CPU. With local ADB, open the process list, search by name or PID and sort by CPU or RAM. Each row shows the name, PID, CPU and resident memory. Shared pages can appear in more than one process. |
| Temperatures | Review battery, processor, GPU and surface readings, plus Android’s thermal throttling level. The chart tracks battery temperature. Open details for CPU, GPU and surface history. Component temperatures use the hottest available sensor for each component. |

### Export readings

- **Export latest reading · CSV** saves a single sample. **Export history · CSV** saves the retained samples. The sample count appears on the history button.
- Pick a writable destination in Android. The CSV excludes device identifiers and process names. Export the history before leaving Monitor. Older column labels such as `CPU_DeployX_pct` and `RAM_DeployX_PSS_B` refer to bridge by kope.

## Files

### Send to another device

1. Open **Files → Send → Choose files**. Select one or more files and check the list.
2. Tap **Share nearby** to open Android’s share sheet. Choose Quick Share if available or select another app. Complete the transfer in that app.
3. For a direct copy, choose a destination under **Paired devices** instead. Use **Pair device** to add a destination. Check the device name and confirm the copy.
4. Keep the transfer open. The completion message names the new folder under **Downloads** on the receiving Android. If you tap **Stop**, check that folder before sending again.

Android’s file picker grants access to the file or folders you select. Keep this page open until the transfer finishes.

### Copy one file

1. Go to **Files → Copy**. Under **Source**, tap **Choose file**. Check the displayed name and size.
2. Under **Destination**, choose **Save a copy**. Select the location and confirm the filename in Android.
3. Follow the progress or tap **Stop**. If interrupted, check the destination for an incomplete copy.

### Copy a batch between folders

1. Open **Files → Folders**. Use **Choose folder** for the source and destination. Pick two different folders. **Swap folders** reverses the copy direction.
2. Tap a subfolder to open it. Use **Parent folder** to move up within the permitted tree. Toggle **Show hidden files** and use **Refresh** to reload the list.
3. Check filenames and available sizes. Tap individual files or **Select all files**. **Clear selection** deselects the current group. Select files in each subfolder separately.
4. Tap **Copy new files**. Review the source, destination and filenames. Confirm with **Copy new files** or choose **Cancel**.
5. Track completed files and bytes. **Stop** cancels the remaining work. The summary separates files copied, names already present and unfinished transfers. Existing names are skipped.

## Diagnostics

### Save a device report

Open **Advanced → Diagnostics**. Review the model, Android version, API level, security patch, supported CPU architectures, available cores, system RAM and free space on the data volume. Tap **Save report** and choose a location. The text file contains the fields shown on this page.

## Activity and logs

| View | Actions |
| --- | --- |
| **Home → Activity** or **Advanced → Activity** | Review the latest 80 recorded actions in the current session with timestamps. Tap **Clear activity** to empty the list. |
| **Advanced → bridge by kope logcat** | Read up to 150 recent lines from bridge by kope’s own process. The view refreshes every three seconds. Use **Pause**, **Resume** or **Refresh**. A failed read can leave the previous snapshot visible. |
| **Search logs** | Enter text to filter the app log without matching case. Compare the matching count with the total. Clear the search to see the full snapshot. |
| **Export TXT** | Freeze the filtered lines and review the count. Tap **Choose destination** to save plain text or **Cancel** to dismiss the export. Use **Resume** when ready to continue reading. |
| **Advanced → ADB tools → System Logcat** | With local ADB connected, read the Android system buffer, search it, filter warnings and errors, refresh or clear and close the snapshot. |

**Review before sharing.** The two log readers shorten long messages and mask some sensitive values, including recognized credentials and paths. Check the remaining text for personal information before saving or sharing it.

## Settings, permissions and help

| Where | What you can do |
| --- | --- |
| **Settings → Appearance** | Choose **System** to follow Android, **Light** for the light palette or **Dark** for the Onyx palette. The selected preference is saved. |
| **Settings → Appearance → App icon** | **Automatic** follows the phone’s light or dark mode independently of the interface theme. Select **Light** for Ópalo or **Dark** for Ónix to keep a fixed icon. The launcher can take a moment to refresh. |
| **Settings → Appearance → Add installer to Quick Settings** | [Add the bridge · ADB tile](#add-the-installer-shortcut) to open Installer from the notification shade. |
| **Settings → Updates** | [Check for a new version](#update-bridge), review the changes or turn automatic checks on or off. |
| **Settings → Language** | Choose **Use device language**, English, Spanish, French, German, Brazilian Portuguese, Simplified Chinese, Japanese or Russian. English is the fallback. |
| **Settings → Permissions** | Open **App settings** to inspect Android permissions and storage. **Installer** opens permission to install unknown apps. **Local ADB** opens Devices, **USB** opens the USB panel and **Termux** opens Installer for command access. |
| **Settings → About** | Check the version, Android requirement and copyright notice. Open **Freeware terms**, **Third-party notices**, **DM Sans** or **scrcpy** to read the terms offline. Tap **Close** to return. |
| **Settings → Help** or **Home → Info** | Open First launch, Module guides, Permissions, Connect ADB or About. Each module guide links directly to its tool. |
| **Settings → First launch** | Repeat the welcome and connection choices. **Skip for now** returns to the previous page when the guide was opened from there. |
| **Settings → Replay launch** | Return Home and replay the launch animation. |
| **Inside a tool → Info** | Read instructions for the current task. The screen-sharing panels include session privacy information. Installer explains Android’s confirmation prompt. |
| **Inside a tool → Settings** | Change appearance or language and open bridge by kope’s Android app settings. Close the panel to return to the tool. |

| **Settings**<br><a href="images/0.7.0/settings.png"><img src="images/0.7.0/settings.png" width="240" alt="Settings"></a> | **App icon**<br><a href="images/0.7.0/icons.png"><img src="images/0.7.0/icons.png" width="240" alt="App icon"></a> |
| :---: | :---: |

## ADB operation reference

These are the Android services and command families behind the actions in this manual. bridge by kope handles the connection and parameters for the buttons. For **ADB terminal**, type the device-side command directly, for example `wm density`. Review it before running it.

| Operation | Android interface | Used by |
| --- | --- | --- |
| Find a pairing service | `_adb-tls-pairing._tcp` | Devices → Detect port while pairing |
| Find a connection service | `_adb-tls-connect._tcp` | Devices → Detect port after pairing and automatic reconnection |
| Authorize and identify this phone | Pairing code, TLS and a temporary local identity check | Devices → Pair and Connect |
| Inspect the active user and profiles | `am get-current-user`, `pm list users` | Advanced ADB and installation checks |
| Read system switches | `settings get global adb_wifi_enabled`, `settings get global low_power` | Wireless debugging and battery saver status |
| Read display geometry | `wm size`, `wm density` | Screen and system, Local ADB controls |
| Preview and restore display settings | Android window manager size and density overrides, defaults and timed rollback | Resolution and density |
| Read system events | `logcat` with the system buffer, a 100-line limit and timestamps | System Logcat |
| Read app events | Android’s local `logcat` with the current process ID and a 150-line limit | bridge by kope logcat, available without an ADB connection |
| Run one shell command | ADB execution stream | Local ADB controls → ADB terminal |
| Forward TCP traffic | Local loopback listener and an ADB TCP channel | Local TCP forwarding |
| Request a normal restart | ADB reboot service | Local ADB controls → Restart phone |
| List remote packages | `pm list packages` | Apps → Choose device → Find package |
| Copy to a paired Android | ADB file sync | Files → Send → Paired devices |
| List installers in Downloads | `find` and file metadata in the phone’s public Download directory | Filename, format, size and date where available |
| Create an installation | `pm install-create` | Local ADB and Termux installation sessions |
| Stream APK parts | `pm install-write` | Base APK and split APKs |
| Finish or abandon a session | `pm install-commit`, `pm install-abandon` | Installation result and cleanup |
| Check installation | `pm list packages --user 0 --show-versioncode` | Confirm the expected package and version, including after a lost reply |
| Handle XAPK expansion data | Destination checks, directory creation, exclusive file creation, transfer and size checks | Local ADB expansion-file step |
| Use Termux’s ADB client | `adb connect`, `get-state`, `shell -T` and a SHA-256 check of each part | Termux installation method |
| Read CPU counters and clocks | `/proc/stat` and CPU frequency entries | Total CPU, per-core activity and frequencies |
| Read memory data | `/proc/meminfo` and ZRAM statistics | File cache and compressed memory |
| Inspect graphics hardware | GPU driver model, clock and activity entries | GPU details |
| Read heat sensors | Android thermal service | CPU, GPU and surface temperatures |
| List and measure processes | `ps` and per-process counters | Process name, PID, CPU and resident RAM |
| Verify the other phone | Android notification service | First Wi-Fi connection to a remote Android |
| Transfer the scrcpy server | ADB file synchronization | Wi-Fi and USB screen sessions |
| Start the server | Android’s `app_process` launcher | scrcpy 5.1 for the selected session |
| Carry the selected streams | Per-session ADB socket channels | H.264 video, output audio and input events |
| End a connection | Disconnect the selected session and close its streams | Local ADB, remote viewer or USB session |

[Back to the manual index](#bridge-by-kope-user-manual) · [Screenshot gallery](GALLERY.md)
