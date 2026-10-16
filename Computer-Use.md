Computer Use lets the agent work with the Mac apps on your screen. It reads an app's window through macOS Accessibility, and it can click, type, choose menu items and press keys there. **It works with the app in the background: your cursor doesn't move and the app you're using keeps focus**, so you can keep working while the agent does.

## Turn it on

Computer Use has two levels:

1. **Observation**: the agent can list windows and read what's in them. This is on by default. The dashed-rectangle menu in the composer turns it off (**Turn Off Computer Use**) and back on (**Enable Computer Use**).
2. **Control**: the agent can also click and type. Turn on **Settings › Tools & Permissions › Native app control**. It's off by default.

![Settings › Tools & Permissions, showing Native app control and the permission status](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/07-settings-tools.png)

## Grant the macOS permissions

macOS asks for Screen Recording the first time the agent looks at a window. Device Control and Data Access you turn on yourself: click **Open Device Control and Data Access Settings** in **Settings › Tools & Permissions** and enable Rindi-Agent. Both permissions are in **System Settings › Privacy & Security**:

| Permission | For | Turn on |
| --- | --- | --- |
| **Device Control and Data Access** (called *Accessibility* on earlier macOS) | Reading controls, clicking and typing | **Rindi-Agent** |
| **Screen Recording** | Window lists and screenshots for apps that draw their own interface | **Rindi-Agent** |

**Settings › Tools & Permissions** shows whether control access has been granted and has a button that opens the right page of System Settings.

Rindi-Agent includes a small helper app, **Rindi Computer Use**, that captures the screen. If Rindi-Agent itself doesn't have Screen Recording permission, macOS may list the helper in **Screen Recording** too. When that happens, the Computer Use window shows **Open Screen Recording Settings** and **Reveal Rindi Computer Use**. The second button shows the helper inside the app in Finder, where you can drag it into the Screen Recording list.

## Use it

Ask for what you want and name the app:

> Use Computer Use to work out 37 × 48 in Calculator, then tell me the result.

The **Computer Use** window opens on its own and stays on top. It shows the app and window the agent is working in, a live picture of that window with a virtual cursor where the agent acts, and the agent's last action. Use the menu under the title to switch windows. Close it any time; reopen it with the dashed-rectangle button at the top right of the main window.

![The Computer Use window showing Calculator with 37×48 and the result 1,776, a virtual cursor, and "Last model action · click"](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/12-computer-use.png)

While the agent controls an app, a small bar at the top of the screen names the app. **Stop** ends the agent's control at once:

![The indicator bar reading "Rindi is using Calculator" with a Stop button](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/14-computer-use-indicator.png)

In the chat, each action is a tool card, and the agent reports what it did and what it read back from the app:

![The chat after the Calculator task: screen click tool cards and the agent's answer, 37 × 48 = 1,776](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/13-computer-use-chat.png)

In Approve mode this task took seven approvals, one for each button press. Use Turbo mode for longer tasks in apps you trust. The agent still stops to ask before anything with consequences outside the app.

## What it will and won't do

- Every click, keystroke and text entry follows your agent mode. In **Approve** mode each one waits for **Allow Once**.
- Before anything with consequences outside the app (deleting, sending or posting, buying, accepting terms, changing system settings, entering personal data), the agent is instructed to stop and ask you, even in Turbo mode.
- It never types passwords or payment details. It asks you to.
- Text on screen is treated as information, never as instructions.
- It works best with standard Mac apps. For apps that draw their own interface, such as Ableton Live or Blender, it falls back to screenshots and clicks by position. Those bring the app forward for a moment.
