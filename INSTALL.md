# Installing Jemre

## Before you start

- A Mac with Apple silicon and macOS 27 or later.
- Turn on Dictation in **System Settings > Keyboard > Dictation**, and add the language you will speak (English, Turkish or both).
- Recommended: turn on **Apple Intelligence** in System Settings. Jemre uses its on-device model to understand sentences that are not built-in commands and to learn most new ones. All 135 built-in commands work without it.

## Install

1. Download the `.dmg` file from the [latest release](https://github.com/tuna-kara/jemre/releases/latest). Only download Jemre from this page.
2. Open it and drag **Jemre** to **Applications**.
3. Open Jemre. Your Mac will say it cannot check the app. Click **Done**, not "Move to Trash".

   <img src="assets/install-1-blocked.png" width="260" alt="Mac warning: Jemre Not Opened, with the buttons Move to Trash and Done">

4. Go to **System Settings > Privacy & Security**, scroll down to **Security** and click **Open Anyway**.

   <img src="assets/install-2-settings.png" width="480" alt="Privacy & Security settings with the Open Anyway button next to Jemre">

5. Your Mac asks once more. Click **Open Anyway** again, then confirm with Touch ID or your password. After this, Jemre opens normally.

   <img src="assets/install-3-confirm.png" width="260" alt="Second warning with the buttons Move to Trash, Open Anyway and Done">

### Why does my Mac block it?

Apple checks apps from developers in its paid program. Jemre is a free project outside that program, so Apple has not checked it, and your Mac tells you so. Only continue if you are comfortable with that. [Apple explains the warning here](https://support.apple.com/en-us/102445).

To make sure your download is the file I published, compare its checksum with the one on the release page:

```
shasum -a 256 ~/Downloads/<name of the file you downloaded>
```

## First launch

A setup window lists every permission Jemre can use. Allow the ones you want and skip the rest. [PRIVACY.md](PRIVACY.md) explains each one.

<img src="assets/install-4-setup.png" width="400" alt="Jemre setup window listing the permissions, each with Allow and Not now">

- **Accessibility:** on macOS 27, press **Add** under the list, choose Jemre, accept the warning and confirm.
- **Screen Recording:** lets Jemre read text on the screen with Apple Vision. You may need to reopen Jemre after allowing it.

Then press the right ⌘ key once and say "what can I say". To stop, say "stop listening" or press the key twice. You can change the key in Jemre's Settings.

## Update

Quit Jemre, download the new version and replace the app in Applications. Your Mac may ask you to allow it again, as in steps 3 to 5. Jemre does not check for updates by itself; to hear about new versions, click **Watch > Custom > Releases** on this repository.

## Uninstall

1. Quit Jemre from its menu and move it to the Trash.
2. Delete the folder `~/Library/Application Support/Jemre`.
3. Remove Jemre from the lists in **System Settings > Privacy & Security**.
