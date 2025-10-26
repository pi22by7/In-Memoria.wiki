# Connecting AI Tools (MCP Integration)

This guide explains how to connect various AI coding assistants and editors (MCP clients) to the In Memoria server. Once connected, your AI assistant will be able to access the learned intelligence about your codebase.

> **Important Distinction**: This guide is for configuring your **AI tool (the client)**. For instructions on how to configure the **In Memoria server itself** (e.g., its database, performance, or logging), please see the [[Configuration]] page.

## Prerequisite: Run the Server

Before any client can connect, the In Memoria MCP server must be running in your project's root directory. Open a terminal and run:

```bash
npx in-memoria server
```

The server will start and wait for connections from your AI tools.

---

## Integration Guides

### 1. Cursor

Cursor integrates with MCP servers via a project-specific or global `mcp.json` file.

1.  **Create the configuration file**: Create a file named `mcp.json` in one of these locations:
    *   **Project-specific**: `.cursor/mcp.json` (recommended)
    *   **Global**: `~/.cursor/mcp.json`

2.  **Add the server configuration**: Paste the following JSON into your `mcp.json` file. This tells Cursor how to start the In Memoria server.

    ```json
    {
      "mcpServers": {
        "in-memoria": {
          "command": "npx",
          "args": ["in-memoria", "server"]
        }
      }
    }
    ```

3.  **Restart Cursor**: Relaunch the Cursor editor. It will automatically detect the configuration and connect to the In Memoria server.

### 2. OpenCode

OpenCode uses a project-level `opencode.jsonc` file to configure MCP servers.

1.  **Locate or create the configuration file**: Find the `opencode.jsonc` (or `opencode.json`) file in the root of your project.

2.  **Add the server configuration**: Add the following `mcp` block to your configuration file. This defines a local MCP server named `in-memoria`.

    ```jsonc
    {
      "$schema": "https://opencode.ai/config.json",
      // ... other opencode settings

      "mcp": {
        "in-memoria": {
          "type": "local",
          "command": ["npx", "in-memoria", "server"],
          "enabled": true
        }
      }
    }
    ```

3.  **Reload OpenCode**: Reload the editor for the changes to take effect.

### 3. Claude Desktop

Claude's desktop application can be configured via its main JSON configuration file.

1.  **Locate your configuration file**:
    *   **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
    *   **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
    *   **Linux**: `~/.config/Claude/claude_desktop_config.json`

2.  **Edit the file**: Add the following `mcpServers` block to the JSON file. If the block already exists, add `"in-memoria"` to it.

    ```json
    {
      "mcpServers": {
        "in-memoria": {
          "command": "npx",
          "args": ["in-memoria", "server"]
        }
      }
    }
    ```

3.  **Restart Claude**: Relaunch the Claude desktop application.

### 4. Claude Code CLI

The `claude` command-line tool has a built-in command for adding MCP servers.

1.  **Run the command**: Execute the following in your terminal.

    ```bash
    claude mcp add in-memoria -- npx in-memoria server
    ```

2.  **Verify**: You can check that the server was added by running `claude mcp list`.

### 5. GitHub Copilot (in VS Code)

Integration with GitHub Copilot in Visual Studio Code is achieved through a combination of workspace-aware instructions and specialized chat modes.

#### Method 1: Automatic Instructions

The In Memoria repository includes a file at `.github/copilot-instructions.md`. When you open the In Memoria project in VS Code, GitHub Copilot automatically reads this file and uses its contents to understand how to interact with the project and its tools. This provides a baseline level of integration without any manual setup.

#### Method 2: Specialized Chat Modes

For more powerful, task-specific integration, the project provides three chat modes in the `.github/chatmodes/` directory.

*   `inmemoria-explorer.chatmode.md`: Optimized for intelligent codebase navigation and exploration.
*   `inmemoria-feature.chatmode.md`: Tailored for implementing new features using the project's learned patterns.
*   `inmemoria-review.chatmode.md`: Designed for performing code reviews with a focus on consistency and adherence to learned patterns.

**How to use Chat Modes in VS Code:**

1.  Open the Command Palette (`Cmd+Shift+P` on macOS, `Ctrl+Shift+P` on Windows/Linux).
2.  Type and select **"Chat: Configure Chat Modes..."**.
3.  VS Code will open a `chatmodes.json` file. Add a path to one of the chat mode files from the In Memoria repository.

    ```json
    {
      "inmemoria-feature": {
        "path": "/path/to/in-memoria/.github/chatmodes/inmemoria-feature.chatmode.md"
      }
    }
    ```
4.  Now, in the Copilot chat view, you can select the `@inmemoria-feature` mode to start an intelligent feature implementation session.

### 6. Gemini CLI

Integration with command-line agents like the Gemini CLI is typically configured at the infrastructure level when the agent is launched. The agent needs to be told how to start and communicate with the MCP server.

While the exact command may vary, it would conceptually look like this:

```bash
# This is a hypothetical example
gemini-cli --mcp-server "npx in-memoria server"
```

This command tells the Gemini CLI to start the `in-memoria` process as its MCP server, allowing the Gemini agent to access all the In Memoria tools during the session.