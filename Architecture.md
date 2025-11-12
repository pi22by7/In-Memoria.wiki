# System Architecture

This document provides a detailed look at the architecture of "In Memoria". The system is designed as a hybrid, local-first application that combines a high-performance Rust core with a flexible TypeScript/Node.js server.

## 1. High-Level Diagram

The overall data flow and component interaction can be visualized as follows:

```
┌───────────────────────┐    MCP     ┌────────────────────┐    napi-rs    ┌───────────────────┐
│  AI Tool (Claude)   │◄──────────►│  TypeScript Server   │◄──────────────►│   Rust Core         │
└───────────────────────┘            └──────────┬─────────┘               │  • AST Parser       │
                                              │                           │  • Pattern Learner  │
                                              │                           │  • Semantic Engine  │
                                              ▼                           │  • Blueprint System │
                                   ┌────────────────────┐               └───────────────────┘
                                   │ SQLite (persistent)  │
                                   │ SurrealDB (persist.) │
                                   └────────────────────┘
```

## 2. Data and Execution Flow

A typical end-to-end execution flow for learning and then querying intelligence looks like this:

1.  **Initiation**: A user or an AI agent triggers a learning process via the `learn` command or the `auto_learn_if_needed` tool.
2.  **Orchestration**: The **TypeScript Application** receives the request.
3.  **File System Scan**: The application scans the target project directory for source files.
4.  **Analysis Invocation**: For each file, the TypeScript `SemanticEngine` calls into the **Rust Core** via the `napi-rs` bindings, passing the file content.
5.  **Parsing**: The Rust `ParserManager` selects the correct `tree-sitter` grammar and parses the code into an AST.
6.  **Extraction**: A language-specific `Extractor` traverses the AST, identifying nodes for classes, functions, etc., and transforms them into generic `SemanticConcept` structs.
7.  **Analysis**: The collection of concepts is passed to the analysis modules (`ComplexityAnalyzer`, `RelationshipLearner`, etc.) to generate metrics and link concepts together.
8.  **Pattern Learning**: The `PatternLearningEngine` analyzes the concepts and code to discover naming, structural, and implementation patterns.
9.  **Return to TypeScript**: The results (concepts, patterns, metrics) are returned to the TypeScript layer.
10. **Storage**: The `SQLiteDatabase` class in the TypeScript layer saves the structured data (concepts, patterns) to the `in-memoria.db` file. The `SemanticVectorDB` generates embeddings for key concepts and stores them in the persistent SurrealDB instance.
11. **Querying**: Later, an AI agent sends a `call-tool` request (e.g., `get_pattern_recommendations`) to the MCP server.
12. **Retrieval**: The corresponding tool implementation in TypeScript queries the SQLite and/or SurrealDB databases to retrieve the relevant learned intelligence.
13. **Response**: The retrieved intelligence is formatted and sent back to the AI agent as the tool's response.

---

## 3. Component Deep Dive

### Rust Core

The high-performance heart of In Memoria, responsible for all heavy-lifting related to code analysis.

*   **Source Location**: `rust-core/`
*   **Key Modules**:
    *   **Parsing (`rust-core/src/parsing/`)**: This module's primary goal is to convert source code into a usable AST. The `ParserManager` is the key struct here, holding a `HashMap` of initialized `tree-sitter` parsers for each language. This ensures that grammars are loaded only once.
    *   **Extractors (`rust-core/src/extractors/`)**: These modules contain the language-specific intelligence. Each extractor, like `TypeScriptExtractor`, implements a function `extract_concepts` that takes a `tree_sitter::Node` and recursively walks it, matching node `kind`s (e.g., `class_declaration`) to create `SemanticConcept`s.
    *   **Analysis (`rust-core/src/analysis/`)**: This is where the raw concepts are enriched. 
        *   `BlueprintAnalyzer` is used for quick, initial scans, looking for file and directory names that indicate project structure (e.g., `package.json`, `src/components`).
        *   `FrameworkDetector` complements this by reading dependency files (`package.json`, `Cargo.toml`) to identify libraries like React or Tokio.
        *   `ComplexityAnalyzer` and `RelationshipLearner` operate on the full set of extracted concepts to build a graph of the codebase and measure its complexity.
    *   **Patterns (`rust-core/src/patterns/`)**: This is the ML-like part of the core. 
        *   `NamingPatternAnalyzer` uses regex rules to classify identifiers into `camelCase`, `PascalCase`, etc., and determines the dominant convention for different contexts (functions, classes).
        *   `StructuralPatternAnalyzer` and `ImplementationPatternAnalyzer` use `ArchitectureSignature`s and `PatternSignature`s—structs that define the expected characteristics of a pattern (e.g., required methods, directory names)—to detect high-level patterns like MVC or Singleton.

### TypeScript/Node.js Application

This layer acts as the orchestrator and the main interface to the outside world.

*   **Source Location**: `src/`
*   **Key Components**:
    *   **MCP Server (`src/mcp-server/server.ts`)**: The `CodeCartographerMCP` class is the central component. It initializes all other TypeScript components and sets up request handlers for the MCP `Server` from the `@modelcontextprotocol/sdk`. Its most important method is `routeToolCall`, which acts as a giant `switch` statement, delegating tool calls to the appropriate service.
    *   **Engines (`src/engines/`)**: The `SemanticEngine` and `PatternEngine` are TypeScript classes that provide a clean, high-level API for interacting with the Rust core. They are responsible for calling the `napi-rs` bound functions and handling the data that is passed back and forth. They also implement a `CircuitBreaker` pattern (`src/utils/circuit-breaker.ts`) to gracefully handle cases where the Rust native module might fail, allowing the application to continue with reduced functionality.
    *   **Storage (`src/storage/`)**: This layer provides an abstraction over the physical databases. The `SQLiteDatabase` class uses `better-sqlite3` to offer methods like `insertSemanticConcept`, hiding the raw SQL. The `SemanticVectorDB` class configures and interacts with the `surrealdb` instance, handling the generation of embeddings locally using transformers.js and performing similarity searches.

### Storage Layer

In Memoria uses a hybrid, local-first storage approach.

*   **SQLite (`in-memoria.db`)**: This file, stored at the root of the analyzed project, is the primary persistent store. It holds structured, relational data. Its schema is defined in `src/storage/schema.sql` and includes tables like:
    *   `semantic_concepts`: Stores every function, class, etc.
    *   `developer_patterns`: Stores learned patterns like naming conventions.
    *   `feature_map`, `entry_points`, `key_directories`: Store the project blueprint data.
    *   See the [[Database Schema]] page for a full breakdown.
*   **SurrealDB (Persistent)**: This is used as a high-speed vector database for semantic search. The system uses SurrealDB with the SurrealKV storage engine, persisting vector embeddings to `in-memoria-vectors.db/`. When code is analyzed, vector embeddings are generated locally using transformers.js (all-MiniLM-L6-v2 model) and stored persistently. This allows for extremely fast similarity searches without a separate database server, and embeddings are retained across server restarts.

### NAPI Bindings (`src/rust-bindings.ts`)

The entire Rust core is compiled into a native `.node` binary for each target platform (e.g., `linux-x64`, `darwin-arm64`). The `rust-bindings.ts` file is responsible for loading the correct binary for the current operating system and architecture. It then re-exports the Rust structs that have been decorated with `#[napi]`, making them available to the rest of the TypeScript application as if they were native classes.
