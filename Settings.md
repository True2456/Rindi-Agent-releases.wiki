Open **Settings** with ⌘, or the button at the bottom of the sidebar. Use the search field to find any setting by name. Changes apply immediately.

| Page | What's there |
| --- | --- |
| **General** | Default thinking effort, showing reasoning, background notifications, [refusal ablation](Settings#refusal-ablation), appearance, and how many worker agents run in parallel |
| **Models** | Each model's folder, context length, maximum output, and speed options; **Model Setup…** |
| **Performance** | Automatic compaction of long chats, how many recent conversations stay in memory, the SSD conversation cache, and the GPU buffer pool |
| **Instructions** | Your global instructions file and installed skills |
| **Tools & Permissions** | Plan guidance, the workspace sandbox, the approval policy, Native app control, each tool on or off, and execution limits |
| **Voice** | [Reading replies aloud](Voice): voice, rate and volume |
| **MCP Servers** | Model Context Protocol servers |
| **Logs** | The runtime log, with **Copy**, **Show Log File** and **Clear** |
| **About** | Version, memory, [updates](Updating), data folder, runtime log, and **Reset…** |

![Settings › Models, showing the folder, context length and options for the 27B model](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/06-settings-models.png)

**About › Reset…** returns every setting to its default. Models, chats and workspaces are kept.

## Refusal ablation

**Settings › General › Refusal ablation** loosens the model's refusals, for security and red-team lab work where the stock model declines legitimate requests. It works only with **Qwen 3.8 Flash Next (with refusal directions)** from Model Setup. With the other models the slider has no effect.

- At **0** (Off, the default), the model behaves exactly like the stock one.
- Around **1–2**, over-eager refusals are loosened.
- Higher values remove refusals broadly, and replies become less coherent.

Nothing is changed in the model files. The setting applies while the model runs, and you can change it or turn it off at any time. Your agent mode and approvals work the same at every setting.
