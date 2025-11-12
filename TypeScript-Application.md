# TypeScript Application Deep Dive

This document provides an in-depth look at the TypeScript/Node.js application that orchestrates the In Memoria system. While the [[Rust Core]] handles the heavy analysis, the TypeScript layer is responsible for the CLI, the MCP server, data storage, and coordinating all the different components.

*   **Main Source Directory**: `src/`

---

## 1. Application Entry Point (`src/index.ts`)

The application starts here. This file is a command-line dispatcher that parses `process.argv` to determine which action to take.

```typescript
// Simplified from src/index.ts
async function main() {
  const args = process.argv.slice(2);
  const command = args[0];

  switch (command) {
    case 'server':
      await runServer();
      break;
    case 'learn':
      const learnPath = args[1] || process.cwd();
      await learnCodebase(learnPath);
      break;
    // ... other commands
  }
}
```

*   **Key Responsibilities**:
    *   **Command Routing**: It delegates to different functions based on the CLI command (e.g., `runServer`, `learnCodebase`).
    *   **Component Initialization**: For commands like `learn` or `watch`, it is responsible for creating instances of the necessary components like `SQLiteDatabase`, `SemanticEngine`, and `PatternEngine`.

---

## 2. MCP Server (`src/mcp-server/`)

This is the most critical part of the application for AI agent interaction.

*   **Primary File**: `src/mcp-server/server.ts`

#### `CodeCartographerMCP` Class

This class encapsulates the entire MCP server logic.

1.  **Initialization**: The constructor creates an instance of the `@modelcontextprotocol/sdk` `Server`. It then calls `initializeComponents`, which sets up the database connections and analysis engines. This ensures that all necessary components are ready before the server starts accepting requests.

2.  **Request Handling**: The `setupHandlers` method registers handlers for the two main MCP request types:
    *   `ListToolsRequestSchema`: The handler for this request gathers all tool definitions from the various tool modules (`core-analysis.ts`, `intelligence-tools.ts`, etc.) and returns them as a single list to the AI agent.
    *   `CallToolRequestSchema`: This is the workhorse. The handler extracts the tool `name` and `arguments` from the request.

3.  **Tool Routing and Validation**: The `routeToolCall` method is the central dispatcher. 
    *   First, it finds the appropriate Zod validation schema for the requested tool from the `VALIDATION_SCHEMAS` map in `src/mcp-server/validation.ts`.
    *   It calls `validateInput` to parse and validate the arguments provided by the AI agent. This is a critical step for security and stability, preventing malformed inputs from crashing the server.
    *   Finally, it uses a large `switch` statement to call the correct method on the appropriate tool service class (e.g., `this.coreTools.analyzeCodebase(args)`).

#### Tool Modules (`src/mcp-server/tools/`)

Each file in this directory represents a logical grouping of tools.

*   **`core-analysis.ts`**: Contains tools that perform direct, real-time analysis on the current state of the files, without necessarily relying on the pre-learned database. This is for getting immediate information.
*   **`intelligence-tools.ts`**: Contains the most powerful tools that query the knowledge base built by the `learn` command. These tools provide recommendations, predictions, and deep insights.
*   **`automation-tools.ts`**: Provides tools for agents to manage the In Memoria system itself, most notably `auto_learn_if_needed`.
*   **`monitoring-tools.ts`**: Exposes the internal state and health of the system for diagnostics.

---

## 3. Analysis Engines (`src/engines/`)

These TypeScript classes act as a clean, high-level API layer on top of the Rust core. They hide the complexity of interacting with the native `napi-rs` bindings.

*   **`semantic-engine.ts`**: The `SemanticEngine` class is a wrapper around the `SemanticAnalyzer` from Rust. Its methods, like `learnFromCodebase`, directly call the corresponding methods on the Rust object. It also incorporates a **Circuit Breaker** (`src/utils/circuit-breaker.ts`). If the Rust binary fails repeatedly, the circuit breaker will "trip," and the engine will fall back to a simplified, less powerful TypeScript implementation (`fallbackAnalysis`), preventing a total crash.

*   **`pattern-engine.ts`**: Similarly, this engine wraps the `PatternLearner` from the Rust core, providing methods like `learnFromCodebase` and `findRelevantPatterns`.

---

## 4. Storage Layer (`src/storage/`)

This layer is responsible for all data persistence.

*   **`sqlite-db.ts`**: The `SQLiteDatabase` class uses the `better-sqlite3` library for synchronous, high-performance access to the local database file. It provides type-safe methods for all database operations (e.g., `insertSemanticConcept`, `getDeveloperPatterns`). It also instantiates the `DatabaseMigrator`.

*   **`migrations.ts`**: The `DatabaseMigrator` class is responsible for evolving the database schema over time. It contains a series of migration scripts, each with an `up` (and sometimes `down`) SQL command. When the application starts, it checks the current database version and applies any pending migrations in order, ensuring the schema is always correct.

*   **`vector-db.ts`**: The `SemanticVectorDB` class is a wrapper around `surrealdb`. It is configured to use persistent storage with SurrealKV (`surrealkv://in-memoria-vectors.db`). Its key responsibilities are:
    1.  **Generating Embeddings**: The `generateEmbedding` method uses a local embedding model (`Xenova/all-MiniLM-L6-v2`) via the `@xenova/transformers` library. All embeddings are generated locally without any external API calls.
    2.  **Storing and Searching**: It provides methods like `storeCodeEmbedding` and `findSimilarCode` to manage the persistent vector index. Embeddings are retained across server restarts.

---

## 5. Utilities (`src/utils/`)

This directory contains cross-cutting concerns and helper modules.

*   **`circuit-breaker.ts`**: A crucial utility for resilience. It wraps calls to the Rust core. If the native code panics or fails multiple times, the circuit breaker trips and redirects calls to a safe fallback, preventing the entire server from crashing.
*   **`progress-tracker.ts` & `console-progress.ts`**: A sophisticated progress reporting system used during the `learn` command. `ProgressTracker` is an event emitter that tracks multiple weighted phases of a task. `ConsoleProgressRenderer` listens to these events and renders smooth, updating progress bars in the console, providing a much better user experience than simple log spam.
*   **`error-types.ts`**: Defines a custom `InMemoriaError` class and an `ErrorFactory` to create structured, MCP-compliant errors. This ensures that when things go wrong, the AI agent receives a detailed, machine-readable error response.
*   **`performance-profiler.ts`**: A simple but effective profiler used to measure the performance of key operations. It provides the `timed` decorator and `globalProfiler` singleton to easily wrap functions and collect metrics.
