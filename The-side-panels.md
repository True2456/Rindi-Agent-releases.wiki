The buttons at the top right of the window open panels beside the chat. The ⌥⌘ shortcuts are listed in [section 10](Keyboard-shortcuts-and-slash-commands).

## Source Control

![The Source Control panel with todo.py modified, staging buttons, and an empty commit message field](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/09-source-control.png)

Shows the branch, changed files and the working diff. Stage files one by one or with **Stage All**, write a message or click **Generate with AI** (written by Apple's on-device model), and **Commit**. Switch branches from the **Branch** menu, and **Pull** or **Push** to the remote.

## Files

![The file browser for todo-cli, with todo.py marked as modified](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/10-files.png)

Browse the workspace, filter by name, and open a file to view or edit it. Files changed since the last commit are marked **M**. The eye icon at the bottom shows or hides hidden files.

## Terminal

A terminal for your own commands in the workspace folder. Commands run with the same sandbox and timeout as the agent's (set in **Settings › Tools & Permissions**). ↑ and ↓ recall earlier commands.

Long-running processes the agent starts, such as a development server or a test watcher, appear above the composer with their live output and a stop button.

## Browser

An isolated web browser that the agent can drive for web development and research, and that you can use yourself. **Detach** moves it to its own window. It shares no cookies or sign-ins with Safari or your other browsers.

## Board

![The board for todo-cli with three cards in Backlog, next to the chat where the agent created them](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/11-board.png)

Each workspace has a task board with **Backlog**, **Doing**, **Review**, **Done** and **Blocked** columns. You or the agent can add cards. When you ask it to work on the cards, the agent can hand them to **worker agents**, sub-agents that run in parallel on the same model. Each worker has its own session, shown under the main one in the sidebar. The **Chat** and **Activity** tabs show messages between the agents and what each one did.

**Settings › General › Parallel workers** sets how many workers run at once.
