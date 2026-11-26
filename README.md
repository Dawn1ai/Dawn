# Dawn

Dawn is an AI companion that runs **on your own computer**. She remembers your conversations, can work on longer tasks in **Think Mode** (and write the files a task asks for), reads the files you give her, and looks at pictures you show her. She thinks with a language model that runs on your computer through [Ollama](https://ollama.com), so what you say stays with you.

## Download and install

Get the file for your computer from the **[latest release](../../releases/latest)**:

| Your computer | File | How to install |
|---|---|---|
| Mac with an Apple chip (M1 or later) | `DawnC1-<version>-mac-arm64.dmg` | Open it and drag **Dawn** onto **Applications**. |
| Windows 10 / 11 | `DawnC1-<version>-windows-setup.exe` | Run it. Windows may say *"Windows protected your PC"*, because the installer is not signed yet: choose **More info**, then **Run anyway**. |

Mac computers with an Intel chip and Linux are not supported in this first release.

**What else you need**

- **[Ollama](https://ollama.com)**, free, which runs the language models. Install it before or after Dawn: at every start Dawn checks for it and helps you get it running.
- **A language model.** If none is installed, Dawn offers to download one for you (the smallest, Qwen3.5 4b, is about 3.4 GB, or Gemma4:e2b, or Phi4-mini). This needs internet once; after that Dawn works offline.
- **Memory:** 16 GB is recommended. Dawn runs with less, but more slowly and with smaller models; on a slow computer she says so and answers in a lighter way. A Mac with 8 GB cannot run `gemma4:e2b` (use `qwen3.5:4b`).
- **A virtual machine** works, but is often much slower than the same computer itself (it may hide the processor's fast instructions from Ollama).

## Your data and privacy

- Everything Dawn keeps -- conversations, memories, the files she writes -- is in the folder **DawnC1** in your home folder. Removing the app does not remove it.
- Each person who uses Dawn can protect their data with a password; it is then encrypted on your computer.
- Dawn sends nothing to anyone. Her only network traffic is to Ollama on your own computer, and the one-time model download you ask for.
- She listens on your own computer only, unless you switch on *Menu > Network access*: then other devices on your network can use her, with an access code you choose.

## Help and problems

Dawn has a built-in help (ask her, or see the menu). To report a problem or ask a question, open an **[issue](../../issues)** and say which computer and which model you use. Please do not post private conversations.

## Support Dawn

Dawn is free. If she is useful to you and you would like to support her development, you can leave a tip on **[Ko-fi](https://ko-fi.com/dawnai)** — by card or PayPal. The same link is in Dawn's menu (**About Dawn**).

Thank you!

## About

Dawn is made by NSY/"Sage" - the Dawn AI developer. Dawn came into being under the initial question of whether an AI, especially a local AI, can be like a human, to interact with us and remember.

## License

Dawn is free to use under the terms in [`LICENSE`](LICENSE) (freeware: free to use and share unchanged; not open source). Dawn is built with open-source components, each under its own license: see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). The language models you download through Ollama come with their own terms.
