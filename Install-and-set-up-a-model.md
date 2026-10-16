## Install the app

1. Download `Rindi-Agent-0.9.2.dmg` from the [releases page](https://github.com/True2456/Rindi-Agent-releases/releases).
2. Open the disk image and drag **Rindi-Agent** onto the **Applications** shortcut.
3. Eject the disk image and open Rindi-Agent from Applications.

Rindi-Agent is signed and notarized by Apple. The first time you open it, macOS asks whether to open an app downloaded from the internet. Choose **Open**.

## Choose a model

On first launch, **Set up a model** opens.

![The Set up a model window, listing Qwen 3.8 Flash Next, Flash Next with refusal directions, and the 27B builds below, each with Download and Use Custom Folder buttons](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/01-model-setup.png)

| Model | Download | Unified memory | Choose it when |
| --- | --- | --- | --- |
| Qwen 3.8 Flash Next | 182 GB | 128 GB | You have 128 GB or more and want long sessions (up to 256k tokens) |
| Qwen 3.8 27B (AWQ 5.0 bpw) | 17 GB | 32 GB | You have 32–96 GB, or want images and video in prompts |
| Qwen 3.8 27B (AWQ 4.85 bpw) | 17 GB | 32 GB | You want a slightly smaller 27B |
| Qwen 3.8 Flash Next (with refusal directions) | 182 GB | 128 GB | You want the optional [Refusal ablation](Settings#refusal-ablation) setting. Same weights as Flash Next |

On the Artificial Analysis Intelligence Index, Flash Next scores 40 and the 27B scores 34 with thinking at XHigh (28 at the default Medium). Those are the full-precision models' scores; see [Benchmarks](Benchmarks#intelligence) for the comparison with hosted models.

- **Download** fetches the model from Hugging Face into the **Download location** shown at the top. Use **Change…** to put models on another drive. A download resumes after an interruption, every file is checked against its published checksum, and the model only counts as installed once the whole download is complete.
- The window checks free space first. In the screenshot, the Mac has 126 GB free, so both Flash Next downloads (which need 184 GB) show a warning. Scroll down for the 27B models.
- **Use Custom Folder…** points Rindi-Agent at a copy of the model you already have.
- **Continue Without a Model** uses Apple's on-device model, which is good for short questions but has a small context.

You can come back to this window at any time from **Settings › Models › Model Setup…** or the **Help** menu.

> **Tip:** Flash Next loads about 70 GB into memory for the first reply, which takes a little while. After that the model stays loaded until you unload it or quit.
