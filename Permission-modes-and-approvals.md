The agent mode, chosen in the composer, sets how much the agent may do on its own:

| Mode | Reading and searching | Editing files and running commands |
| --- | --- | --- |
| **Plan** | Allowed | Blocked: the agent investigates and proposes |
| **Approve** (default) | Allowed | Each one waits for you |
| **Turbo** | Allowed | Allowed inside the workspace, without asking |

In **Approve** mode, each command and each file edit shows an **Approval required** card. For a command, the card shows the exact command line:

![An approval card for a find command, with Reject and Allow Once buttons](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/04-approval-command.png)

For an edit, the proposed change appears just above the card:

![An approval card for an edit to todo.py, with the changed lines shown above it](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/05-approval-edit.png)

- **Allow Once** runs that one action. The next one asks again.
- **Reject** refuses it. The agent is told and can try another approach.

Commands run in a sandbox that, by default, can write only inside the workspace. **Settings › Tools & Permissions** sets the sandbox, the approval policy and the tools the model can use independently of the mode (see [section 7](Settings)).
