# Archipelego for Gemini CLI

[Archipelego](https://archipelego.app) is a live whiteboard for software architecture workshops. With this extension, Gemini CLI can draw the architecture of a project on a board, connect the blocks, review it with post-its and narrate a feature step by step, while the people in the room see every change live, on your behalf.

The extension contains:
- the remote MCP server `https://archipelego.app/mcp` (28 tools and 5 prompts), including `import_repository`, which draws the architecture of a Git repository, `plan_build`, which turns a board into a build pack for AI coding agents, `export_architecture` / `import_architecture`, which keep the architecture in Git as FINOS CALM (with C4 and ArchiMate exports), and `search_library` / `read_library_entry` / `create_board_from_library`, which search the Library of recipes and cases (how a named organisation built a named system) and start a board from an entry;
- the `archipelego` skill, which teaches the agent how to build a board in a few batched calls.

## Install

```
gemini extensions install https://github.com/yannickhuchard/archipelego-gemini
```

Or add the server to `~/.gemini/settings.json` by hand:

```json
{ "mcpServers": { "archipelego": { "httpUrl": "https://archipelego.app/mcp" } } }
```

## Sign-in and access

The first time a tool is used, Gemini CLI opens Archipelego in your browser: choose the boards the agent may use and whether it may edit them, then **Allow**. No account and no API key are needed. Sign in again with `/mcp auth archipelego`. Disconnect the agent from a board in the board's **Share** sheet.

## Privacy and support

- Privacy policy: https://archipelego.app/legal
- Documentation: https://archipelego.app/docs/en/user/ai-plugins.html#gemini
- Support: contact@archipelego.app
