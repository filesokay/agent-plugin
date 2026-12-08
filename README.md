# FilesOkay plugin for AI coding agents

This plugin adds the FilesOkay MCP server and the FilesOkay skill to Cursor (now Grok Build), Antigravity CLI or Gemini CLI in one install. Your AI coding agent finds the right operation, sends the files from your computer, runs the job on your Workspace's credits and saves the results where you ask.

## Install

Cursor (Grok Build): once FilesOkay is listed in the Cursor Marketplace, search for it in the marketplace panel and select **Install**. Until then, connect the server as the [MCP server docs](https://filesokay.com/en/docs/mcp) show.

Antigravity CLI:

```sh
agy plugin install https://github.com/filesokay/agent-plugin
```

Gemini CLI:

```sh
gemini extensions install https://github.com/filesokay/agent-plugin
```

Then sign in to FilesOkay when your agent asks. FilesOkay works in Workspaces with an active subscription.

For other AI coding agents, the [MCP server docs](https://filesokay.com/en/docs/mcp) show how to connect, and the skill is in [filesokay/skills](https://github.com/filesokay/skills).

## License

MIT. See [LICENSE](LICENSE).
