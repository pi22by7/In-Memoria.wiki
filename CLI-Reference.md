# CLI Reference

Complete command-line interface reference for In Memoria. Master all commands to efficiently manage codebase intelligence and MCP server operations.

## Global Options

All commands support these global options:

```bash
--help, -h          Show help information
--version, -V       Show version number
--config, -c        Path to config file (default: ~/.in-memoria/config.json)
--debug             Enable debug output
--verbose, -v       Verbose logging
--quiet, -q         Minimal output
--no-color          Disable colored output
```

## Commands Overview

```bash
in-memoria <command> [options]

Commands:
  server                     Start MCP server for AI tool integration
  setup --interactive        Interactive setup wizard (recommended for first time)
  debug [path] [options]     Run diagnostics and troubleshooting
  watch [path]              Start file watcher for real-time intelligence updates
  learn [path]              Learn from codebase and build intelligence
  analyze [path]            Analyze codebase and show insights
  init [path]               Initialize In Memoria for a project (basic)
  version, --version, -v     Show version information
```

## Core Commands

### `server` - Start MCP Server

Start the Model Context Protocol server for AI tool integration.

```bash
in-memoria server

# The server uses stdio by default for MCP compatibility
# No additional options are currently supported
```

#### Server Output
```bash
$ in-memoria server

Starting In Memoria MCP Server...
Initializing In Memoria components...
Attempting to initialize database at: ./in-memoria.db
SQLite database initialized successfully
Vector database initialized
Analysis engines initialized
Tool collections initialized
In Memoria components initialized successfully
In Memoria MCP Server started
```

### `setup` - Interactive Setup Wizard

Comprehensive setup wizard for first-time configuration.

```bash
in-memoria setup --interactive

# This is the recommended way to set up In Memoria
# Provides guided configuration for your project
```

#### Setup Process
```bash
$ in-memoria setup --interactive

� Welcome to In Memoria Interactive Setup!
This wizard will help you configure In Memoria for your project.

Project name (my-project): MyApp
Project path (/current/path): /path/to/project

🔍 Detecting languages in your project...
Found: typescript, javascript, python
Use detected languages? (Y/n): y

🧠 Intelligence Configuration:
Enable real-time analysis? (Y/n): y
Enable pattern learning? (Y/n): y
Enable enhanced vector embeddings? (requires OpenAI API key) (y/N): n

📁 File Watching Configuration:
Customize file watching patterns? (y/N): n
Customize ignored paths? (y/N): n

📚 Initial Learning:
Perform initial learning now? (recommended) (Y/n): y

⚙️  Creating configuration...
✅ Configuration saved to: /path/to/project/.in-memoria/config.json

🧠 Starting initial learning...
📊 Concepts learned: 89
🔍 Patterns learned: 156
� Files analyzed: 247

✅ Setup completed successfully!
```

### `learn` - Learn from Codebase

Analyze a codebase and build persistent intelligence.

```bash
in-memoria learn [path]

Arguments:
  path                Path to analyze (default: current directory)

Examples:
  in-memoria learn                    # Learn current directory
  in-memoria learn ./src              # Learn src directory
  in-memoria learn /path/to/project   # Learn specific path
```

#### Learning Process Output
```bash
$ in-memoria learn ./my-project

Learning from codebase: ./my-project
Extracting semantic concepts...
Learned 89 semantic concepts
Learning coding patterns...
Learned 156 coding patterns
Learning complete! Intelligence stored for future sessions.
```

### `analyze` - Analyze Codebase

Analyze a codebase and show insights without storing intelligence.

```bash
in-memoria analyze [path]

Arguments:
  path                Path to analyze (default: current directory)

Examples:
  in-memoria analyze                  # Analyze current directory
  in-memoria analyze ./src            # Analyze src directory
```

#### Analysis Output
```bash
$ in-memoria analyze ./my-project

Analyzing codebase: ./my-project

=== Codebase Analysis Results ===
Languages: TypeScript, JavaScript, Python
Frameworks: React, Express, FastAPI
Fresh concepts found: 45
Stored concepts available: 89
Fresh patterns found: 23
Stored patterns available: 156
Complexity: Cyclomatic=15.2, Cognitive=8.7

Fresh Concepts (from current analysis):
  - UserService (class) - confidence: 95.0%
  - handleAuth (function) - confidence: 87.3%
  - ApiResponse (interface) - confidence: 91.2%

Stored Concepts (from learning):
  - AuthProvider (component) - confidence: 92.5%
  - validateInput (function) - confidence: 88.9%

Fresh Patterns:
  - error_handling: Result type pattern (frequency: 85)
  - naming: camelCase functions (frequency: 92)

Stored Patterns (from learning):
  - architectural: Service layer pattern (frequency: 78)
  - testing: Jest unit tests (frequency: 65)
```

### `watch` - File Watcher

Start file watcher for real-time intelligence updates.

```bash
in-memoria watch [path]

Arguments:
  path                Path to watch (default: current directory)

Examples:
  in-memoria watch                    # Watch current directory
  in-memoria watch ./src              # Watch src directory
```

#### Watcher Output
```bash
$ in-memoria watch ./my-project

Starting file watcher for: ./my-project
File watcher started. Press Ctrl+C to stop.
File changed: src/UserService.ts (modified)
Analysis complete: function_added, pattern_updated
File changed: src/components/Button.tsx (added)
Analysis complete: component_pattern, react_hook_usage
```

### `init` - Initialize Project

Initialize In Memoria for a project with basic configuration.

```bash
in-memoria init [path]

Arguments:
  path                Path to initialize (default: current directory)

Examples:
  in-memoria init                     # Initialize current directory
  in-memoria init ./new-project       # Initialize specific path
```

#### Initialization Output
```bash
$ in-memoria init ./my-project

Initializing In Memoria for project: ./my-project
✅ In Memoria initialized!
Configuration saved to: ./my-project/.in-memoria/config.json

Next steps:
1. Run `in-memoria learn` to learn from your codebase
2. Run `in-memoria server` to start the MCP server
3. Run `in-memoria watch` to monitor file changes
```

### `debug` - Diagnostics & Troubleshooting

Run comprehensive diagnostics to identify issues.

```bash
in-memoria debug [path] [options]

Arguments:
  path                Path to diagnose (default: current directory)

Options:
  --verbose           Show detailed diagnostic information
  --validate          Validate intelligence data consistency
  --performance       Analyze performance characteristics
  --no-database       Skip database diagnostics
  --no-intelligence   Skip intelligence diagnostics
  --no-filesystem     Skip filesystem diagnostics

Examples:
  in-memoria debug                    # Basic diagnostics
  in-memoria debug --verbose          # Detailed diagnostics
  in-memoria debug --validate         # Data validation
  in-memoria debug --performance      # Performance analysis
```

#### Debug Output
```bash
$ in-memoria debug --verbose

🔍 In Memoria Debug & Diagnostics
📁 Project: /home/user/my-project
⚡ Verbose: ON

📊 SYSTEM INFORMATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Node.js Version: v20.5.0
  Platform: linux-x64
  Memory Usage: 45MB RSS, 32MB Heap
  ✅ Node.js version is compatible

🗄️  DATABASE DIAGNOSTICS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  📄 Database file: /home/user/my-project/in-memoria.db
  💾 Size: 245KB
  📅 Modified: 2024-01-15T10:30:00.000Z
  ✅ Database file exists and has content
  ✅ Database connection successful
  📊 Schema version: 5/5
  ✅ Database schema is up-to-date
  📈 Stored concepts: 89
  🔍 Stored patterns: 156

🧠 INTELLIGENCE DIAGNOSTICS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✅ Intelligence components initialized successfully
  📊 Available concepts: 89
  🔍 Available patterns: 156
  ⚠️  No OpenAI API key found
  📝 Using local embeddings only

📁 FILE SYSTEM DIAGNOSTICS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  📁 Project directory: /home/user/my-project
  ✅ Project directory exists
  📂 Configuration directory found
  ⚙️  Configuration file exists
  ✅ Configuration file is valid JSON
  📦 Node.js project detected (package.json)
  🗂️  Git repository detected
  ✅ In Memoria entries found in .gitignore

📋 DIAGNOSTIC SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Passed: 12
⚠️  Warnings: 1
❌ Errors: 0

💡 SUGGESTIONS:
1. Set OPENAI_API_KEY environment variable for enhanced features

🎯 OVERALL STATUS:
🟡 Functional with minor issues
```

## Configuration and Environment

### Environment Variables

The following environment variables are supported:

```bash
# OpenAI Integration (optional)
OPENAI_API_KEY          # OpenAI API key for enhanced vector embeddings

# ChromaDB Integration (optional)  
CHROMA_HOST            # ChromaDB host (default: http://localhost:8000)
```

### Project Configuration

In Memoria creates a `.in-memoria/config.json` file in your project:

```json
{
  "version": "0.4.3",
  "project": {
    "name": "my-project",
    "languages": ["typescript", "javascript", "python"]
  },
  "intelligence": {
    "enableRealTimeAnalysis": true,
    "enablePatternLearning": true,
    "vectorEmbeddings": false
  },
  "watching": {
    "patterns": ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"],
    "ignored": ["**/node_modules/**", "**/.git/**", "**/dist/**"],
    "debounceMs": 500
  },
  "mcp": {
    "serverPort": 3000,
    "enableAllTools": true
  }
}
```

## Database and Storage

### Database Location
- **Project Database**: `./in-memoria.db` (in project root)
- **Configuration**: `./.in-memoria/config.json`
- **Environment**: `./.in-memoria/.env` (if created)

### File Watching Patterns

Default patterns based on detected languages:

| Language   | Patterns                    |
|------------|----------------------------|
| TypeScript | `**/*.ts`, `**/*.tsx`      |
| JavaScript | `**/*.js`, `**/*.jsx`      |
| Python     | `**/*.py`                  |
| Rust       | `**/*.rs`                  |
| Go         | `**/*.go`                  |
| Java       | `**/*.java`                |
| C          | `**/*.c`, `**/*.h`         |
| C++        | `**/*.cpp`, `**/*.hpp`     |

### Ignored Paths

Default ignored patterns:
- `**/node_modules/**` - Dependencies
- `**/.git/**` - Version control
- `**/dist/**` - Build output
- `**/build/**` - Build output
- `**/target/**` - Rust build output

## Usage Examples

### Basic Workflow

```bash
# 1. Set up a new project
cd my-project
in-memoria setup --interactive

# 2. Or quick initialization
in-memoria init

# 3. Learn from your codebase
in-memoria learn

# 4. Start MCP server for AI tools
in-memoria server

# 5. Monitor changes (in another terminal)
in-memoria watch
```

### Troubleshooting Workflow

```bash
# 1. Run diagnostics
in-memoria debug --verbose

# 2. Check specific aspects
in-memoria debug --validate --performance

# 3. Analyze without learning
in-memoria analyze ./problematic-directory
```

### Development Workflow

```bash
# 1. Analyze before making changes
in-memoria analyze

# 2. Make code changes
# ... edit files ...

# 3. Re-learn to update intelligence
in-memoria learn

# 4. Verify with analysis
in-memoria analyze
```

## Exit Codes

```bash
0   Success
1   General error
2   Database error
3   File system error
4   Network error
5   Invalid arguments
```

## Tips and Best Practices

### Performance Tips
1. **Use setup wizard**: `in-memoria setup --interactive` for optimal configuration
2. **Watch selectively**: File watcher is most efficient with focused patterns
3. **Regular analysis**: Run `in-memoria analyze` to see insights without full learning
4. **Debug issues**: Use `in-memoria debug --verbose` for troubleshooting

### Integration Tips
1. **Environment variables**: Set `OPENAI_API_KEY` for enhanced embeddings
2. **Gitignore**: Setup adds appropriate entries automatically
3. **Team usage**: Share `.in-memoria/config.json` but not the database file
4. **CI/CD**: Use `in-memoria analyze` in CI for code insights

---

This CLI reference reflects the actual In Memoria implementation. For MCP integration details, see the [MCP Integration Guide](MCP-Integration).
