Rindi-Agent is a coding agent for the Mac that runs Qwen 3.8 models entirely on your computer. The model, your code and your conversations stay on the machine: there is no account, no cloud service and no local server to run.

![Rindi-Agent fixing a failing test in a small Python project](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/03-conversation.png)

> **This is a beta.** Expect rough edges, and please [report what you find](https://github.com/True2456/Rindi-Agent-releases/issues).

**[Download the latest version](https://github.com/True2456/Rindi-Agent-releases/releases)** · [Benchmarks](Benchmarks) · [Release notes](Release-notes) · [Report a problem](https://github.com/True2456/Rindi-Agent-releases/issues)

## Benchmarks

**Intelligence.** On the [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/leaderboards/models), Qwen 3.8 Flash Next scores **40**, between Gemini 3.8 Flash (41) and DeepSeek V4.1 Flash (39). Qwen 3.8 27B scores **34** with thinking set to XHigh. These scores are for the full-precision models; see [Benchmarks](Benchmarks#intelligence) for the comparison and caveats.

**Speed.** Qwen 3.8 Flash Next on a MacBook Pro with an M5 Max and 128 GB, measured over a real 40-turn agent session:

| Context | Prompt processing | Reply (decode) |
| --- | ---: | ---: |
| 0–30k tokens | 1,120 tok/s | 66 tok/s |
| 30–90k tokens | 1,269–1,404 tok/s | 72–83 tok/s |
| 90–150k tokens | 1,072–1,211 tok/s | 77–78 tok/s |
| 150–180k tokens | 1,089 tok/s | 74 tok/s |

When the agent read a 15,000-token file into a conversation that was already 155,000 tokens long, its reply started 14 seconds later. [Benchmarks](Benchmarks) has the method, every context range, and the per-turn data.

## User guide

1. [Install and set up a model](Install-and-set-up-a-model)
2. [Workspaces and sessions](Workspaces-and-sessions)
3. [Working with the agent](Working-with-the-agent)
4. [Permission modes and approvals](Permission-modes-and-approvals)
5. [The side panels](The-side-panels)
6. [Computer Use](Computer-Use)
7. [Voice](Voice)
8. [Settings](Settings)
9. [Instructions, skills and MCP servers](Instructions-skills-and-MCP-servers)
10. [Keyboard shortcuts and slash commands](Keyboard-shortcuts-and-slash-commands)
11. [Where your data lives](Where-your-data-lives)
12. [Troubleshooting](Troubleshooting)
13. [Updating](Updating)
