# Taskaid plugins

Plugins that connect AI assistants and coding tools to [Taskaid](https://taskaid.ai), published by Satria Technologies Private Limited.

Taskaid is task management between you and your agents. Work, context and next steps stay connected across conversations and assistants. In a coding tool, the agent can park something you noticed mid-change as a task with a day on it, pick a task up by its reference and carry on from its note, and mark it done when the fix is merged.

**Connection.** The plugin talks only to taskaid.ai: the MCP server at `https://taskaid.ai/mcp`, and Taskaid's OAuth sign-in under `https://taskaid.ai/.well-known/` and `https://taskaid.ai/oauth/`. You sign in with your Taskaid account in the browser; there's no API key, and the plugin stores no credentials. Each action runs as your own account, limited to what you approved.

## Claude

1. Open [Taskaid in Claude's directory](https://claude.ai/directory/connectors/taskaid) and connect it.
2. Sign in to Taskaid in the browser and approve the access you want to grant. On Team and Enterprise plans, an Owner adds Taskaid for the organization first, and each member then connects their own account.

Claude Code picks the connection up from the same account as **claude.ai Taskaid**. The `claude` folder is Taskaid's plugin for Claude's directory and uses the same server; [its README](claude/README.md) covers Cowork and Claude Code. [Taskaid for Claude](https://taskaid.ai/integrations/claude) and [Taskaid for Claude Code](https://taskaid.ai/integrations/claude-code) have prompts to try and troubleshooting.

## Cursor

1. Add Taskaid from the [Cursor Marketplace](https://cursor.com/marketplace).
2. In **Customize**, choose **Authenticate** on the Taskaid server and approve the access you want to grant.

If you added Taskaid to `mcp.json` before, Cursor treats that entry and the plugin as two sources for one server and runs only one of them. Choose the plugin as the source in **Customize**, or remove the entry.

[Taskaid for Cursor](https://taskaid.ai/integrations/cursor) has prompts to try and troubleshooting.

## Grok Build

1. Add Taskaid from the xAI Official marketplace: type `/marketplace` in Grok Build, or run `grok plugin install taskaid --trust`.
2. In a session, open `/mcps`, select **taskaid**, press `i` and approve the access you want to grant.

## Gemini CLI

1. Install the extension: `gemini extensions install https://github.com/satriahq/taskaid-plugins`.
2. In a session, run `/mcp auth taskaid` and approve the access you want to grant.

## Google Antigravity

1. Install the plugin: `agy plugin install https://github.com/satriahq/taskaid-plugins`.
2. In `agy`, open `/plugin`, expand **taskaid** under **Installed** and choose **Sign in**; the Antigravity app opens the sign-in itself when the server first connects. Approve the access you want to grant. In `agy`, paste the code Antigravity's page then shows.

The server is named **taskaid_taskaid**, as it is when `agy plugin import gemini` brings over the Gemini CLI extension. [Taskaid for Google Antigravity](https://taskaid.ai/integrations/antigravity) has prompts to try and troubleshooting.

## Hermes Agent

1. Install the plugin: `hermes plugins install taskaid --enable`.
2. Sign in with `hermes mcp add taskaid --url https://taskaid.ai/mcp --auth oauth` and approve the access you want to grant. This needs Hermes Agent 1.0 or later.

[The plugin's README](hermes/README.md) adds Taskaid's skills, and [Taskaid for Hermes Agent](https://taskaid.ai/integrations/hermes) has prompts to try and troubleshooting.

## Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=taskaid&config=%7B%22url%22%3A%22https%3A%2F%2Ftaskaid.ai%2Fmcp%22%7D)

1. Choose **Add to Kiro**, or add `"taskaid": { "url": "https://taskaid.ai/mcp" }` under `mcpServers` in Kiro's MCP configuration.
2. Under **MCP Servers** in Kiro's panel, choose **Authenticate** on **taskaid**, then **Open** to let Kiro open the sign-in in your browser. Approve the access you want to grant.

[Taskaid for Kiro](https://taskaid.ai/integrations/kiro) has prompts to try and troubleshooting.

## VS Code

1. Run **MCP: Add Server…** from the Command Palette, choose **HTTP**, enter `https://taskaid.ai/mcp` and use `taskaid` as the server ID.
2. In Agent mode, ask Copilot something like "What's on my Taskaid plan for today?" When it asks to connect to **taskaid**, choose **Authenticate** and approve the access you want to grant in the browser.

Allow Taskaid's skills and tools when Copilot asks for them.

[Taskaid for Visual Studio Code](https://taskaid.ai/integrations/vscode) has prompts to try and troubleshooting.

## Disconnect

Remove Taskaid in Claude, log out of the server in Cursor's **Customize**, run `grok plugin uninstall taskaid`, `gemini extensions uninstall taskaid` or `agy plugin uninstall taskaid`, run `hermes mcp remove taskaid` and `hermes plugins uninstall taskaid`, remove `taskaid` from Kiro's MCP configuration, or remove it from VS Code's MCP servers. You can also disconnect an app under **Connected apps** in Taskaid's [Settings](https://taskaid.ai/settings); for Antigravity and Kiro, do that too, since both keep their sign-in after Taskaid is removed.

The [MCP server reference](https://taskaid.ai/docs/mcp) describes the tools. Taskaid's [Privacy Policy](https://taskaid.ai/privacy) and [Terms of Service](https://taskaid.ai/terms) apply.

## Support

Write to [support@taskaid.ai](mailto:support@taskaid.ai) or use [taskaid.ai/support](https://taskaid.ai/support).

## License

[MIT](LICENSE)
