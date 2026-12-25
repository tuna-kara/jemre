<p align="center">
  <img src="assets/icon.png" width="128" alt="Jemre icon">
</p>
<h1 align="center">Jemre</h1>
<p align="center"><b>Talk to your Mac. It does it. Your voice never leaves the machine.</b></p>
<p align="center">
  <a href="https://github.com/tuna-kara/jemre/releases/latest"><b>Download for Mac</b></a> ·
  <a href="INSTALL.md">Install guide</a> ·
  <a href="https://github.com/tuna-kara/jemre/issues/new/choose">Suggest a feature</a>
</p>

Jemre is a small menu bar app that runs your Mac by voice. Press the right ⌘ key once, then say what you want, one command after another. Say "stop listening" when you are done.

It speaks English and also supports Turkish. If your Mac is set to Turkish, Jemre opens in Turkish; otherwise it opens in English. You can switch from its menu at any time.

![Jemre searching Wikipedia, opening an article, pressing a link by its number, switching apps, changing a word, moving a window and tidying a desktop by voice](assets/demo.gif)

*Real screen recording on a demo screen, with pauses trimmed, some close-ups and slightly faster playback. The commands were spoken by a synthetic voice and fed to Jemre as audio. The desktop shown is a demo folder, and Jemre really moves its files. Web pages: [Wikipedia](https://en.wikipedia.org), text under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).* [Watch as video](assets/demo.mp4)

**Free, but not open source.** This repository holds the app downloads, the documentation and the issue tracker. It does not contain the source code.

## Why Jemre

- **It runs on your Mac.** Speech is recognized with Apple's on-device technology. No account, no API key, no cloud service.
- **It is quick.** Commands it knows are matched directly. Apple's on-device language model, when your Mac has it, only helps with sentences Jemre does not know.
- **It is careful.** Ordinary conversation is meant to be ignored. Jemre refuses to press buttons such as "Send", "Buy" and "Delete", and asks before it moves a file to the Trash.

## What you can say

| | For example |
|---|---|
| Apps and windows | "open Safari", "move the window to the left", "put Safari and Notes side by side" |
| Browser | "go to YouTube", "search Google for wireless headphones", "next tab", "scroll down" |
| Video and music | "pause the video", "skip forward 30 seconds", "next video" |
| Clicking | "click Settings", "open the second result", or "show numbers" and then the number |
| Writing | "start dictation", "select the last sentence", "change Monday to Friday" |
| Files in Finder | "new folder called Trips", "rename it to Budget", "find the invoice PDF" |
| Mac settings | "turn on dark mode", "set the volume to 30", "take a screenshot" |
| Time and plans | "set a timer for 10 minutes", "remind me to call Mom tomorrow at 9 am" |
| Quick answers | "what is 125 times 8", "how many kilometers in 5 miles", "battery level" |
| Fixing mistakes | "undo", "not that one, the next one", "do that 5 times" |

Say "what can I say" to see examples in the app. You can also add your own commands, each with up to 8 steps.

## What you need

- A Mac with Apple silicon (M1 or later)
- macOS 27 or later
- Dictation turned on for the language you will speak
- Optional: Apple Intelligence

Jemre was developed and measured on one Mac (M4, 16 GB, macOS 27). Other Macs have not been tested yet.

## Install

Download, drag to Applications, open. Jemre is not notarized by Apple, so your Mac blocks it the first time and you have to allow it once in System Settings. [The install guide](INSTALL.md) shows how, and explains why.

## Good to know before you try it

- Jemre will mishear you sometimes, most often on app and file names.
- Most testing used synthetic voices. In the latest full run, 93 to 97 percent of the spoken test sentences were heard and understood correctly. Real voices and rooms will vary.
- It asks for powerful permissions, because pressing buttons and reading the screen requires them. [PRIVACY.md](PRIVACY.md) lists each one, what it is for and what stops working without it.
- Extra CPU use with Jemre running, including Apple's speech recognition, measured on that M4 as a share of one core: about 0% when not listening, 3 to 4.5% listening in a quiet room, about 25% while you speak. Listening turns itself off after 10 quiet minutes.

## Ideas and bugs

This app gets better when people tell me what they need. [Open an issue](https://github.com/tuna-kara/jemre/issues/new/choose) to suggest a feature or report a bug. The code is closed, so pull requests for the app itself are not possible.

For security problems, see [SECURITY.md](SECURITY.md).

## License

Free to use, at home and at work. You may not sell it, modify it or redistribute it. See [LICENSE](LICENSE).
