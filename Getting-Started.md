# Getting Started

This guide provides the essential steps to get the "In Memoria" project up and running on your local machine for development and testing.

## Prerequisites

Before you begin, ensure you have the following installed:

*   **Node.js**: Version 18 or higher.
*   **Rust**: Version 1.70 or higher (including `cargo`). This is only required if you need to build the Rust core from source; otherwise, the pre-compiled binary for your platform will be downloaded during `npm install`.

## Installation

1.  **Clone the Repository**

    ```bash
    git clone https://github.com/pi22by7/in-memoria
    cd in-memoria
    ```

2.  **Install Dependencies**

    This command installs all Node.js dependencies and downloads the appropriate pre-compiled Rust binary for your operating system and architecture.

    ```bash
    npm install
    ```

## Building the Project

If you make changes to the source code, you will need to rebuild the project.

*   **Full Build**: Compiles both the TypeScript application and the Rust core.
    ```bash
    npm run build
    ```

*   **Build Rust Core Only**: If you only made changes in the `rust-core/` directory.
    ```bash
    npm run build:rust
    ```

*   **Build TypeScript Only**: If you only made changes in the `src/` directory.
    ```bash
    npm run build:ts
    ```

## Running the Application

"In Memoria" is primarily a command-line tool. You can interact with it using `npx in-memoria <command>`.

### 1. Learn from a Codebase

This is the first step for any new project. The `learn` command analyzes a codebase and builds the initial intelligence database.

```bash
# Usage: npx in-memoria learn [path]
npx in-memoria learn ./path/to/your/project
```

This process can take some time, especially on the first run for a large codebase. It will create an `in-memoria.db` file in your project's root directory.

### 2. Start the MCP Server

To expose the learned intelligence to AI agents, start the MCP server.

```bash
npx in-memoria server
```

This command starts a server that listens for requests from AI tools that support the Model Context Protocol, such as Claude or Copilot.

### 3. Interactive Setup

For a guided experience, you can use the interactive setup wizard.

```bash
npx in-memoria setup --interactive
```

This will ask you a series of questions to configure In Memoria for your project and can perform the initial learning step automatically.

## Development

*   **Run in Development Mode**: To automatically watch for changes in the TypeScript source and rebuild, use:
    ```bash
    npm run dev
    ```

*   **Run Tests**: The project has a comprehensive test suite. To execute all tests, run:
    ```bash
    npm test
    ```