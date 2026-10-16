## The composer

![The composer, with its controls along the bottom](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/02b-composer.png)

From left to right along the bottom of the composer:

| Control | What it does |
| --- | --- |
| Folder | Add a workspace |
| Paper clip | Attach files, images or video (you can also drag them in) |
| Dashed rectangle | Computer Use options (see [section 6](Computer-Use)) |
| **Approve** | The agent mode: **Plan**, **Approve** or **Turbo** (see [section 4](Permission-modes-and-approvals)) |
| **Thinking · Medium** | How long the model thinks before answering: Low, Medium or XHigh. Shift-Tab cycles it. |
| Bar and `0/262.1k` | How much of the model's context the conversation uses |
| Speaker | Read replies aloud (see [section 7](Voice)) |
| Microphone | Dictate a prompt (see [section 7](Voice)) |
| **Flash Next** | The model for the next message |
| **Load** / **Unload** | Load the model ahead of time, or free its memory |
| Arrow | Send (Return). Shift-Return adds a new line. **Stop** (⌘.) replaces it while the agent works. |

Type `/` for commands and `@` for skills. Both open a suggestion list.

## What a turn looks like

Describe the outcome you want. The agent reads the code, runs what it needs, makes the change and checks it:

![The agent's reply after fixing the bug: the root cause, the one-line fix, and the test run that verifies it](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/03-conversation.png)

- **Tool cards** (*Tool · read file*, *Tool · run command*, *Tool · apply patch*) show each step and whether it is *done*, *waiting* or *failed*. Click one to see its arguments and output. The arrow on the right opens it in a larger view.
- **Thinking** sections hold the model's reasoning. They are collapsed by default; you can hide them entirely in **Settings › General**.
- The line under the reply shows the time to the first token, how much of the prompt came from cache, decode speed, and how many speculative drafts were accepted.
- The buttons beside each message copy it, read it aloud, or retry it. The pencil on your own message edits and resends it, and **⋯ › Branch from Here** starts a new chat from that point.

You can switch sessions or workspaces while the agent works. When a reply finishes in the background, Rindi-Agent sends a notification.
