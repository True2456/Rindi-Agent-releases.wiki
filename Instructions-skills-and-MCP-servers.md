## Global instructions

`~/.rindi/AGENTS.md` applies to every workspace: your preferred style, tools, or anything else the agent should always know. Edit it in **Settings › Instructions**, or in any editor. Files in your repositories such as `AGENTS.md` or `CLAUDE.md` aren't loaded automatically; the agent reads them when a task calls for it.

## Skills

A skill is a saved procedure in `~/.rindi/skills/<name>/SKILL.md`. Only each skill's name and description go into the prompt; the agent loads the full text when it needs it. Type `@` and a skill's name to attach it to a message. `/skills` lists your skills and opens the folder. The agent can also write and retire skills, with your approval.

## MCP servers

![The MCP Servers page with no servers configured and an Add Server button](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/08-settings-mcp.png)

Rindi-Agent connects to [Model Context Protocol](https://modelcontextprotocol.io) servers over stdio:

1. In **Settings › MCP Servers**, click **Add Server**.
2. Enter the command that starts it, its arguments and any environment variables. For example: `npx -y @modelcontextprotocol/server-filesystem ~/Documents`.
3. Click **Test**. Rindi-Agent starts the server, lists its tools, and estimates how many tokens their descriptions add to each prompt.

MCP tools are offered in the main chat (not to worker agents) and follow the same approval policy as commands. A server that speaks HTTP can be connected through a stdio proxy such as `mcp-proxy`.
