# What is In Memoria?

In Memoria is persistent intelligence infrastructure that solves the **session amnesia** problem affecting AI coding assistants. Every conversation with Claude, GitHub Copilot, or Cursor starts from scratch, forcing developers to repeatedly explain their codebase architecture, patterns, and preferences.

## The Core Problem

```bash
# Without In Memoria
You: "Refactor this function using our established patterns"
AI: "What patterns? I don't know your codebase."
You: *explains architecture for the 50th time*

# With In Memoria
You: "Refactor this function using our established patterns"
AI: "Based on your preference for functional composition and established naming conventions..."
```

## How It Works

In Memoria acts as an **intelligence layer** between you and AI tools through the Model Context Protocol (MCP). It builds and maintains persistent knowledge about your codebase that AI assistants can access across sessions.

### Key Concepts

#### 1. Pattern Learning

In Memoria analyzes your actual code to understand your preferences:

```typescript
// It learns you consistently use Result types
type ApiResult<T> =
  | { success: true; data: T }
  | { success: false; error: string };

// And suggests this pattern in new code instead of try/catch
```

#### 2. Architectural Memory

Remembers your structural decisions:

```typescript
// Detects your preference for functional composition
const processUser = pipe(validateUser, enrichUserData, saveUser);

// vs object-oriented approaches you avoid
class UserProcessor { ... } // Rarely used in your codebase
```

#### 3. Session Persistence

Knowledge persists across:

- Different AI conversations
- IDE restarts
- Project switches
- Team member sessions

## What Makes In Memoria Different

### vs Traditional RAG (Retrieval Augmented Generation)

- **RAG**: Retrieves relevant code snippets
- **In Memoria**: Understands patterns and predicts behavior

### vs Rule-Based Systems (like Cursor Rules)

- **Rules**: Static, manually defined constraints
- **In Memoria**: Dynamic learning from actual code patterns

### vs Basic Memory Systems

- **Basic Memory**: Stores conversation history
- **In Memoria**: Learns statistical models of coding behavior

## Core Architecture

```
┌─────────────────────┐    MCP    ┌──────────────────────┐    napi-rs    ┌─────────────────────┐
│  AI Tool (Claude)   │◄─────────►│  TypeScript Server   │◄─────────────►│     Rust Core       │
└─────────────────────┘           └──────────┬───────────┘               │  • AST Parser       │
                                             │                          │  • Pattern Learner  │
                                             │                          │  • Semantic Engine  │
                                             ▼                          └─────────────────────┘
                                   ┌──────────────────────┐
                                   │ SQLite + SurrealDB   │
                                   │  (Local Storage)     │
                                   └──────────────────────┘
```

### Component Breakdown

#### Rust Core

- **AST Parser**: Tree-sitter-based parsing for 12 languages
- **Pattern Learner**: Statistical analysis of coding patterns
- **Semantic Engine**: Code relationship mapping with timeout protection

#### TypeScript Layer

- **MCP Server**: 17 tools for AI assistant integration
- **File Watchers**: Real-time codebase monitoring
- **Storage Interface**: SQLite/SurrealDB operations

#### Storage Layer

- **SQLite**: Structured pattern data and metadata
- **SurrealDB**: Vector search and semantic relationships
- **Local-First**: All data stays on your machine

## What In Memoria Learns

### 1. Naming Conventions

```typescript
// Learns patterns like:
const useUserData = () => { ... }      // 'use' prefix for hooks
const handleSubmit = () => { ... }     // 'handle' for events
const formatUserName = (name) => { ... } // 'format' for transforms
```

### 2. Architectural Preferences

```typescript
// Functional composition over classes
const pipeline = compose(validate, transform, save);

// Specific error handling patterns
const result = await safeApiCall().catch(handleApiError);
```

### 3. Project Structure Patterns

```
src/
  components/     # UI components (learned)
  services/      # Business logic (learned)
  utils/         # Pure functions (learned)
  types/         # Type definitions (learned)
```

### 4. Testing Approaches

```typescript
// Learns your testing style
describe("UserService", () => {
  // Integration test preference vs unit tests
  it("should handle complete user workflow", async () => {
    // Your preferred test structure
  });
});
```

## Intelligence Features

### Pattern Recognition

Identifies recurring structures, naming conventions, and architectural decisions with statistical confidence scoring.

### Semantic Analysis

Maps code relationships, understands concept hierarchies, and tracks evolution of architectural decisions.

### Predictive Modeling

Predicts likely implementation approaches based on historical patterns and current context.

### Developer Profiling

Builds models of individual and team coding preferences, expertise areas, and decision patterns.

## Privacy & Security

### Local-First Architecture

- **No Cloud Required**: All processing happens locally
- **No Data Transmission**: Your code never leaves your machine
- **Offline Capable**: Works without internet connection
- **Private by Design**: No external API calls for core functionality

### Optional Cloud Features

- **Team Sharing**: Optionally share pattern models with team members
- **Backup**: Cloud backup of intelligence models (encrypted)
- **Collaboration**: Sync team patterns across machines

## Use Cases

### Individual Developers

- **Consistent Suggestions**: AI matches your personal style
- **Architectural Memory**: Remembers past decisions across projects
- **Learning Acceleration**: Faster context switching between projects

### Development Teams

- **Shared Intelligence**: Team patterns applied consistently
- **Onboarding**: New developers get context-aware assistance immediately
- **Code Review**: AI suggestions align with team standards

### Enterprise Organizations

- **Compliance Patterns**: Learn and enforce security/compliance patterns
- **Architecture Governance**: Ensure AI suggestions follow enterprise standards
- **Knowledge Preservation**: Institutional knowledge persists beyond individual tenure

## Performance Characteristics

### Analysis Speed

- **Smart Filtering**: Automatically excludes `node_modules`, `dist`, build artifacts
- **Incremental Learning**: Only processes changed files in subsequent runs
- **Timeout Protection**: Prevents hanging on complex files
- **Memory Efficient**: Handles large codebases without memory issues

### Runtime Performance

- **Fast Queries**: Sub-100ms response times for pattern recommendations
- **Background Processing**: File watching doesn't block development
- **Efficient Storage**: Compressed representations minimize disk usage
- **Cross-Platform**: Native binaries for Windows, macOS, Linux

## Getting Started

Ready to give your AI tools persistent memory? Start with:

1. **[Installation Guide](Installation)** - Set up In Memoria
2. **[Getting Started](Getting-Started)** - Learn your first codebase
3. **[MCP Integration](MCP-Integration)** - Connect to your AI tools
4. **[Usage Examples](Usage-Examples)** - See it in action

---

_In Memoria transforms AI coding assistants from session-amnesia tools into persistent, context-aware development partners._
