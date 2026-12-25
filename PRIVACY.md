# Privacy

**Jemre has no server, no account, no analytics and no ads. I receive nothing from your Mac.**

## Your voice

Speech is turned into text on your Mac with Apple's on-device speech recognition. Jemre does not save the audio. When a sentence is not one of its known commands, Jemre may ask Apple's on-device language model, if your Mac has it.

## The internet

Jemre itself does not send your data anywhere. When you say "go to YouTube" or "search Google for ...", it opens that page in your browser, and the website sees the visit as usual.

## What is stored on your Mac

In `~/Library/Application Support/Jemre`:

- commands, shortcut names and saved texts you added
- sentences and names you confirmed, so Jemre remembers them
- running timers and alarms

Your settings are kept in the usual macOS preferences.

Clipboard history is kept in memory only and disappears when you quit. Items that password managers mark as private are skipped. You can turn the history off in Settings.

Screenshots and screen recordings you ask for are saved as normal files on your Mac.

To check whether your listening key is already taken, Jemre looks at the shortcut settings of some other voice apps if they are installed. That information is not stored or sent.

## Permissions

Everything is optional except the microphone.

| Permission | What it is for | Without it |
|---|---|---|
| Microphone | hearing your commands | Jemre cannot listen |
| Accessibility | the listening key, pressing buttons, moving windows, typing | you start listening from the menu; opening apps and sites, volume and timers still work |
| Screen Recording | reading text on the screen, screenshots, screen recordings | those commands do not work |
| Reminders, Calendar, Bluetooth | only the commands about them | those commands do not work |
| Automation: Finder, Notes | working with files, writing notes | those commands do not work |
| Automation: your browser | switching to a tab you already have open | sites open in a new tab |

macOS may also ask for Speech Recognition. Jemre needs it to turn speech into text.

You can take back any permission in **System Settings > Privacy & Security**.
