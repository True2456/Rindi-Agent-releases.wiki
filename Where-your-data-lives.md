| Location | Contents |
| --- | --- |
| `~/Library/Application Support/Rindi-Agent` | Settings, workspaces, chats and boards; downloaded models by default |
| `~/Library/Caches/Rindi-Agent/PromptCache` | Saved conversation caches (size set in Settings › Performance) |
| `~/Library/Logs/Rindi-Agent/runtime.log` | Runtime log |
| `~/.rindi` | Global instructions and skills |
| `~/Library/Caches/com.rindi.agent` | Downloaded updates waiting to be installed |

## Uninstall

1. Quit Rindi-Agent and drag it from Applications to the Trash.
2. To remove your data as well, delete the locations above. The first one includes downloaded models, which can be very large.
3. To remove its macOS permissions, including those of the Computer Use helper, run:

   ```bash
   tccutil reset All com.rindi.agent; tccutil reset All com.rindi.agent.computer-use
   ```
