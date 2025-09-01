# In Memoria Wiki

Welcome to the **In Memoria** documentation wiki! In Memoria is a persistent intelligence infrastructure that gives AI coding assistants memory across sessions through the Model Context Protocol (MCP).

**AI coding tools suffer from session amnesia** - they forget everything between conversations, forcing you to repeatedly explain your codebase architecture, patterns, and preferences. In Memoria solves this by building persistent intelligence about your code that AI assistants can access, giving them memory that persists across sessions.

## 🚀 Quick Start

- **New to In Memoria?** Start with the [Getting Started Guide](Getting-Started)
- **Want to understand the architecture?** Check out [Architecture Overview](Architecture)
- **Ready to integrate?** See [MCP Integration Guide](MCP-Integration)
- **Looking for examples?** Browse [Usage Examples](Usage-Examples)

## 📖 Documentation Sections

### 🎯 Core Concepts
- [What is In Memoria?](What-is-In-Memoria) - Understanding the problem and solution
- [Architecture Overview](Architecture) - System design and components
- [Pattern Learning](Pattern-Learning) - How In Memoria learns from your code
- [Memory Persistence](Memory-Persistence) - How knowledge persists across sessions

### 🛠️ Setup & Usage
- [Installation Guide](Installation) - Complete setup instructions
- [Getting Started](Getting-Started) - Your first steps with In Memoria
- [CLI Reference](CLI-Reference) - Command-line interface documentation
- [Configuration](Configuration) - Customizing In Memoria behavior

### 🔌 Integration
- [MCP Integration](MCP-Integration) - Connecting AI tools via Model Context Protocol
- [Claude Desktop Setup](Claude-Desktop-Setup) - Integrating with Claude Desktop
- [VS Code Extension](VS-Code-Extension) - Using with VS Code
- [API Reference](API-Reference) - Programming interfaces

### 🧠 Intelligence Features
- [Code Analysis](Code-Analysis) - Understanding codebase analysis capabilities
- [Pattern Recognition](Pattern-Recognition) - How patterns are identified and learned
- [Semantic Search](Semantic-Search) - Finding code by meaning, not keywords
- [Developer Profiling](Developer-Profiling) - Learning your coding preferences

### 🏗️ Development
- [Contributing Guide](Contributing) - How to contribute to In Memoria
- [Development Setup](Development-Setup) - Setting up the development environment
- [Architecture Decisions](Architecture-Decisions) - Design choices and rationale
- [Testing Guide](Testing) - Running and writing tests

### 📚 Advanced Topics
- [Performance Optimization](Performance) - Tuning for large codebases
- [Multi-Language Support](Multi-Language-Support) - Language-specific features
- [Team Usage](Team-Usage) - Sharing intelligence across teams
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## 🔗 Quick Links

- **Repository**: [github.com/pi22by7/In-Memoria](https://github.com/pi22by7/In-Memoria)
- **NPM Package**: [npmjs.com/package/in-memoria](https://www.npmjs.com/package/in-memoria)
- **Issues**: [Report bugs or request features](https://github.com/pi22by7/In-Memoria/issues)
- **Discussions**: [Join the community discussion](https://github.com/pi22by7/In-Memoria/discussions)

## 💡 Use Cases

In Memoria solves real problems developers face with AI coding tools:

### The Problem
```bash
# What happens now
You: "Refactor this function using our established patterns"
AI: "What patterns? I don't know your codebase."
You: *explains architecture for the 50th time*

# What In Memoria enables
You: "Refactor this function using our established patterns"  
AI: "Based on your preference for functional composition and naming conventions..."
```

### Individual Developers
- **Persistent Context**: AI remembers architectural decisions across sessions
- **Style Learning**: Suggestions match your personal coding patterns  
- **Project Memory**: Previous conversations inform current development
- **Pattern Recognition**: AI learns from your code structure and naming conventions

### Development Teams  
- **Shared Intelligence**: Team patterns learned and applied consistently
- **Onboarding**: New developers get AI assistance understanding team conventions
- **Knowledge Preservation**: Architectural decisions persist beyond individual sessions
- **Code Consistency**: AI suggestions align with established team patterns

### Enterprise Usage
- **Pattern Compliance**: AI understands enterprise coding standards
- **Security Awareness**: Built-in understanding of security and compliance patterns  
- **Scale Handling**: Efficiently processes large, complex codebases
- **Privacy First**: All intelligence stored locally, no data sent to external services

## 🎬 Getting Started in 5 Minutes

```bash
# 1. Install and start the MCP server
npx in-memoria server

# 2. Learn from your codebase
npx in-memoria learn ./your-project

# 3. Connect your AI tool (e.g., Claude Desktop)
# Add to claude_desktop_config.json:
{
  "mcpServers": {
    "in-memoria": {
      "command": "npx",
      "args": ["in-memoria", "server"]
    }
  }
}

# 4. Start using AI with persistent memory!
# Your AI now remembers your patterns across sessions
```

## 🔧 Core Features

### 17 MCP Tools for AI Assistants
In Memoria provides a comprehensive toolkit that AI assistants can use to understand and work with your codebase:

**Getting Started Tools**
- `get_learning_status` - Check what intelligence exists for a project  
- `auto_learn_if_needed` - Automatically learn from codebase if no intelligence exists
- `quick_setup` - Initialize In Memoria for a new project

**Code Analysis Tools**
- `analyze_codebase` - Architectural overview, complexity metrics, and language breakdown
- `get_file_content` - Rich file content with metadata and analysis
- `get_project_structure` - Directory hierarchy and organization pattern analysis
- `search_codebase` - Semantic search that finds code by meaning, not keywords

**Pattern Intelligence Tools**
- `get_pattern_recommendations` - Coding suggestions matching your established style
- `predict_coding_approach` - Problem-solving predictions based on your patterns
- `get_developer_profile` - Access learned coding preferences and decision patterns
- `get_semantic_insights` - Code relationship discovery and architectural concepts

**Learning & Memory Tools**
- `learn_codebase_intelligence` - Manually trigger codebase analysis
- `contribute_insights` - Allow AI to add observations to the knowledge base
- `generate_documentation` - Create docs that understand project patterns

### Multi-Language AST Parsing
Native Tree-sitter parsing for 12 programming languages:
- **Web**: TypeScript, JavaScript, Svelte, Vue
- **Backend**: Python, Rust, Go, Java, C/C++, C#
- **Data**: SQL

### High-Performance Architecture
- **Rust Core**: Tree-sitter parsing, ML pattern learning, semantic analysis
- **TypeScript MCP Layer**: Server implementation and developer experience  
- **Local Storage**: SQLite + SurrealDB for complete privacy
- **Smart Filtering**: Automatic exclusion of `node_modules/`, `dist/`, `.next/`, build artifacts

## 🤝 Community & Support

- **GitHub Discussions**: Ask questions and share ideas
- **Issue Tracker**: Report bugs and request features  
- **Contributing**: Help improve In Memoria
- **Discord**: Real-time community chat (coming soon)

---

*In Memoria gives your AI tools the memory they've been missing. Transform your development workflow with persistent intelligence today.*
