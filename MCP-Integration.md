# MCP Integration Guide

This guide covers integrating In Memoria with AI tools through the Model Context Protocol (MCP). Learn how to connect popular AI assistants and leverage the full power of persistent intelligence.

## What is MCP?

The Model Context Protocol (MCP) is an open standard that enables AI applications to securely access external data sources and tools. In Memoria implements MCP to provide 17 specialized tools that give AI assistants deep understanding of your codebase.

### MCP Benefits

- **Standardized Communication**: Universal protocol across AI tools
- **Secure Access**: Controlled, permission-based tool access
- **Rich Context**: Structured data exchange beyond simple text
- **Tool Composition**: AI assistants can combine multiple tools intelligently

## Quick Setup

### 1. Start the MCP Server

```bash
# Start In Memoria MCP server
in-memoria server

# Server output:
# 🚀 In Memoria MCP server started
# 📡 Listening on stdio for MCP connections
# 🔗 HTTP debug interface at http://localhost:8080
```

### 2. Configure Your AI Tool

Choose your preferred AI assistant:

#### Claude Desktop

Add to `claude_desktop_config.json`:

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

#### Claude CLI

```bash
claude mcp add in-memoria -- npx in-memoria server
```

### 3. Verify Connection

Your AI assistant will now have access to In Memoria's 17 tools. Test with:

```
Show me the architectural patterns in my codebase
```

## Detailed Integration Guides

### Claude Desktop Integration

#### Configuration File Location

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

#### Complete Configuration

```json
{
  "mcpServers": {
    "in-memoria": {
      "command": "npx",
      "args": ["in-memoria", "server"],
      "env": {
        "IN_MEMORIA_LOG_LEVEL": "info",
        "IN_MEMORIA_PORT": "8080"
      }
    }
  },
  "allowedOrigins": ["https://claude.ai"]
}
```

#### Troubleshooting Claude Desktop

```bash
# Check if Claude can find the server
# Look for "In Memoria" in Claude's connected services

# Debug connection issues
npx in-memoria server --debug

# Test server manually
curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{"method": "analyze_codebase", "params": {"path": "."}}'
```

### VS Code Integration

#### Using MCP Extension

1. Install the MCP extension for VS Code
2. Add to `settings.json`:

```json
{
  "mcp.servers": {
    "in-memoria": {
      "command": "npx",
      "args": ["in-memoria", "server"],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

#### Using Continue Extension

```json
{
  "models": [...],
  "mcpServers": [
    {
      "name": "in-memoria",
      "command": "npx",
      "args": ["in-memoria", "server"]
    }
  ]
}
```

### Cursor Integration

#### Configuration

Add to Cursor's MCP settings:

```json
{
  "mcp": {
    "servers": {
      "in-memoria": {
        "command": "npx",
        "args": ["in-memoria", "server"],
        "workingDirectory": "${workspaceFolder}"
      }
    }
  }
}
```

### Custom MCP Clients

#### JavaScript/TypeScript Client

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

async function connectToInMemoria() {
  const transport = new StdioClientTransport({
    command: "npx",
    args: ["in-memoria", "server"],
  });

  const client = new Client(
    {
      name: "my-client",
      version: "1.0.0",
    },
    {
      capabilities: {
        tools: {},
      },
    }
  );

  await client.connect(transport);

  // List available tools
  const tools = await client.listTools();
  console.log("Available tools:", tools);

  // Analyze codebase
  const result = await client.callTool({
    name: "analyze_codebase",
    arguments: { path: "/path/to/project" },
  });

  console.log("Analysis result:", result);
}
```

#### Python Client

```python
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main():
    server_params = StdioServerParameters(
        command="npx",
        args=["in-memoria", "server"]
    )

    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # List tools
            tools = await session.list_tools()
            print(f"Available tools: {[tool.name for tool in tools.tools]}")

            # Analyze codebase
            result = await session.call_tool("analyze_codebase", {
                "path": "/path/to/project"
            })
            print(f"Analysis: {result}")

if __name__ == "__main__":
    asyncio.run(main())
```

## Available MCP Tools

In Memoria provides 17 specialized tools for AI assistants:

### Core Analysis Tools

#### `analyze_codebase`

Perform comprehensive analysis of a codebase including semantic concepts, patterns, and complexity metrics.

```typescript
// Input
{
  "path": "/path/to/project"
}

// Output
{
  "path": "/path/to/project",
  "languages": ["TypeScript", "JavaScript", "Python"],
  "frameworks": ["React", "Express", "FastAPI"],
  "complexity": {
    "cyclomatic": 15.2,
    "cognitive": 8.7,
    "lines": 12500
  },
  "concepts": [
    {
      "name": "UserService",
      "type": "class",
      "confidence": 0.95
    }
  ],
  "patterns": [
    {
      "type": "error_handling",
      "description": "Result type pattern",
      "frequency": 85
    }
  ]
}
```

#### `get_file_content`

Retrieve file content with rich metadata including semantic analysis.

```typescript
// Input
{
  "path": "/path/to/file.ts"
}

// Output
{
  "content": "export const UserService = { ... }",
  "metadata": {
    "size": 1234,
    "lastModified": "2024-01-15T10:30:00Z",
    "language": "typescript",
    "lineCount": 45,
    "semanticConcepts": [
      {
        "name": "UserService",
        "type": "class",
        "confidence": 0.95,
        "lineRange": { "start": 5, "end": 25 }
      }
    ],
    "patterns": [
      {
        "type": "service_pattern",
        "description": "Service layer implementation",
        "confidence": 0.88
      }
    ],
    "complexity": {
      "cyclomatic": 8,
      "cognitive": 6,
      "functions": 3,
      "classes": 1
    },
    "dependencies": ["express", "zod"],
    "exports": ["UserService", "validateUser"]
  }
}
```

#### `get_project_structure`

Get the hierarchical structure with intelligent analysis.

```typescript
// Input
{
  "path": "/path/to/project",
  "maxDepth": 3
}

// Output
{
  "structure": {
    "src": {
      "type": "directory",
      "children": {
        "components": { "type": "directory", "children": [...] },
        "services": { "type": "directory", "children": [...] }
      }
    }
  },
  "summary": {
    "totalFiles": 247,
    "directories": 45,
    "totalSize": 1048576,
    "languages": {
      "typescript": 156,
      "javascript": 91
    },
    "largestFiles": [
      { "name": "UserService.ts", "size": 15000, "path": "src/services/UserService.ts" }
    ],
    "oldestFiles": [...],
    "newestFiles": [...]
  }
}
```

#### `search_codebase`

Advanced search with semantic, text, and pattern-based queries.

```typescript
// Input
{
  "query": "user authentication logic",
  "type": "semantic",
  "limit": 10
}

// Output
{
  "results": [
    {
      "file": "src/auth/AuthService.ts",
      "content": "authentication implementation",
      "score": 0.95,
      "context": "export class AuthService { async authenticate...",
      "metadata": {
        "concept": "AuthService",
        "similarity": 0.95,
        "type": "semantic"
      }
    }
  ],
  "totalFound": 5,
  "searchType": "semantic"
}
```

#### `generate_documentation`

Generate intelligent documentation based on learned patterns.

```typescript
// Input
{
  "path": "/path/to/project",
  "format": "markdown",
  "includeExamples": true,
  "includeArchitecture": true
}

// Output
{
  "documentation": "# Project - Intelligent Documentation\n\n*Generated by In Memoria AI*...",
  "metadata": {
    "generatedAt": "2024-01-15T10:30:00Z",
    "format": "markdown",
    "sections": ["overview", "architecture", "patterns", "concepts", "complexity", "insights"]
  }
}
```

### Intelligence Tools

#### `learn_codebase_intelligence`

Build persistent knowledge from a codebase with detailed progress tracking.

```typescript
// Input
{
  "path": "/path/to/project",
  "force": false
}

// Output
{
  "success": true,
  "conceptsLearned": 89,
  "patternsLearned": 156,
  "timeElapsed": 15200,
  "insights": [
    "🔍 Phase 1: Analyzing codebase structure...",
    "   ✅ Detected languages: TypeScript, JavaScript",
    "   ✅ Found frameworks: React, Express",
    "   ✅ Complexity: 15.2 cyclomatic, 8.7 cognitive",
    "🧠 Phase 2: Learning semantic concepts...",
    "   ✅ Extracted 89 semantic concepts:",
    "     - 45 functions",
    "     - 23 classes",
    "     - 21 interfaces",
    "🔄 Phase 3: Discovering coding patterns...",
    "   ✅ Identified 156 coding patterns:",
    "     - 67 naming patterns",
    "     - 34 implementation patterns",
    "     - 28 structural patterns",
    "🔗 Phase 4: Analyzing relationships and dependencies...",
    "   ✅ Built 234 concept relationships",
    "   ✅ Identified 45 dependency patterns",
    "💾 Phase 5: Synthesizing and storing intelligence...",
    "🎯 Learning Summary:",
    "   ✅ Strong architectural consistency detected",
    "   ✅ Consistent naming conventions (92% confidence)",
    "   ✅ Modular design patterns identified",
    "🔍 Phase 6: Building semantic search index...",
    "   ✅ Created 312 vector embeddings for semantic search",
    "⚡ Learning completed in 15200ms"
  ]
}
```

#### `get_semantic_insights`

Discover code relationships and architectural concepts.

```typescript
// Input
{
  "query": "state management patterns",
  "limit": 5
}

// Output
{
  "insights": [
    {
      "concept": "UserState",
      "relationships": ["UserActions", "UserReducer", "UserService"],
      "usage": {
        "frequency": 85,
        "contexts": ["components/UserProfile.tsx", "services/UserService.ts"]
      },
      "evolution": {
        "firstSeen": "2024-01-01T00:00:00Z",
        "lastModified": "2024-01-15T10:30:00Z",
        "changeCount": 8
      }
    }
  ],
  "totalAvailable": 23
}
```

#### `get_pattern_recommendations`

Get coding suggestions based on learned patterns.

```typescript
// Input
{
  "problemDescription": "Create a new API endpoint",
  "currentFile": "src/api/routes.ts",
  "preferences": {
    "errorHandling": "Result types",
    "validation": "Zod schemas"
  }
}

// Output
{
  "recommendations": [
    {
      "pattern": "result_type_error_handling",
      "description": "Result<T, E> error handling pattern",
      "confidence": 0.92,
      "examples": [
        "type ApiResult<T> = { success: true; data: T } | { success: false; error: string };",
        "const result = await safeApiCall();"
      ],
      "reasoning": "Based on 78 similar occurrences in your codebase"
    }
  ],
  "reasoning": "Found 3 relevant patterns based on your coding history and current context"
}
```

#### `predict_coding_approach`

Predict implementation approach based on your patterns.

```typescript
// Input
{
  "problemDescription": "Add user authentication",
  "context": {
    "currentStack": ["Express", "TypeScript"],
    "preferences": ["JWT", "middleware pattern"]
  }
}

// Output
{
  "approach": "JWT middleware with Result types and Zod validation",
  "confidence": 0.87,
  "reasoning": "Matches your established middleware patterns (89% usage) and error handling approach (92% consistency)",
  "suggestedPatterns": ["AuthMiddleware", "TokenService", "ValidateRequest"],
  "estimatedComplexity": "medium"
}
```

#### `get_developer_profile`

Access your learned coding preferences and patterns.

```typescript
// Input
{
  "includeRecentActivity": true
}

// Output
{
  "preferredPatterns": [
    {
      "pattern": "functional_composition",
      "description": "Functional composition over inheritance",
      "confidence": 0.92,
      "examples": ["const pipeline = pipe(validate, transform, save);"],
      "reasoning": "Used 156 times"
    }
  ],
  "codingStyle": {
    "namingConventions": {
      "functions": "camelCase",
      "components": "PascalCase",
      "constants": "UPPER_SNAKE_CASE"
    },
    "structuralPreferences": [
      "Small, focused functions",
      "Explicit return types",
      "Immutable data patterns"
    ],
    "testingApproach": "Jest with integration tests preferred"
  },
  "expertiseAreas": ["React", "TypeScript", "Node.js"],
  "recentFocus": ["Performance optimization", "Error boundaries"]
}
```

#### `contribute_insights`

Allow AI to contribute observations back to the knowledge base.

```typescript
// Input
{
  "type": "optimization",
  "content": {
    "suggestion": "Consider using React.memo for UserProfile component",
    "rationale": "Component rerenders frequently with same props",
    "impact": "Estimated 15% performance improvement"
  },
  "confidence": 0.78,
  "sourceAgent": "claude-3.5-sonnet",
  "impactPrediction": {
    "performance": "high",
    "maintainability": "neutral",
    "complexity": "low"
  }
}

// Output
{
  "success": true,
  "insightId": "insight_1642345678901_abc123def",
  "message": "Insight successfully added to knowledge base for validation"
}
```

### Automation Tools

#### `auto_learn_if_needed`

Intelligently learn from codebase only when needed.

```typescript
// Input
{
  "path": "/path/to/project",
  "force": false,
  "includeProgress": true
}

// Output
{
  "action": "learned",
  "conceptsLearned": 89,
  "patternsLearned": 156,
  "filesAnalyzed": 245,
  "totalFiles": 1200,
  "timeElapsed": 15200,
  "message": "✅ Learning completed! Analyzed 245 code files and learned 89 concepts and 156 patterns.",
  "status": {
    "hasIntelligence": true,
    "isStale": false,
    "recommendation": "ready"
  },
  "progressData": [
    "🤖 Auto-learning check for: /path/to/project",
    "🧠 Starting intelligent learning...",
    "🔍 Phase 1: Analyzing codebase structure...",
    "   ✅ Discovered 1200 project files",
    "🧠 Phase 2: Learning semantic concepts...",
    "   ✅ Extracted 89 semantic concepts",
    "🔄 Phase 3: Discovering coding patterns...",
    "   ✅ Identified 156 coding patterns",
    "💾 Phase 4: Building search indexes...",
    "⚡ Learning completed in 15200ms"
  ]
}
```

#### `get_learning_status`

Check current intelligence status without learning.

```typescript
// Input
{
  "path": "/path/to/project"
}

// Output
{
  "path": "/path/to/project",
  "hasIntelligence": true,
  "isStale": false,
  "conceptsStored": 89,
  "patternsStored": 156,
  "filesInProject": 1200,
  "codeFilesInProject": 245,
  "lastLearningTime": "2024-01-15T10:30:00Z",
  "recommendation": "ready",
  "message": "Intelligence is ready! 89 concepts and 156 patterns available."
}
```

#### `quick_setup`

Complete setup for immediate AI agent use.

```typescript
// Input
{
  "path": "/path/to/project",
  "skipLearning": false
}

// Output
{
  "success": true,
  "projectPath": "/path/to/project",
  "steps": [
    {
      "step": "project_check",
      "status": "completed",
      "message": "Project detected at /path/to/project",
      "details": {
        "total": 1200,
        "codeFiles": 245
      }
    },
    {
      "step": "database_init",
      "status": "completed",
      "message": "Database initialized and migrations applied",
      "details": {
        "version": 3,
        "tablesReady": true
      }
    },
    {
      "step": "learning",
      "status": "completed",
      "message": "✅ Learning completed! Analyzed 245 code files and learned 89 concepts and 156 patterns."
    },
    {
      "step": "verification",
      "status": "completed",
      "message": "Intelligence is ready! 89 concepts and 156 patterns available."
    }
  ],
  "message": "✅ Quick setup completed! In Memoria is ready for AI agent use.",
  "readyForAgents": true
}
```

### Monitoring Tools

#### `get_system_status`

Comprehensive system health and status monitoring.

```typescript
// Input
{
  "includeMetrics": true,
  "includeDiagnostics": false
}

// Output
{
  "success": true,
  "status": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "0.4.3",
    "status": "operational",
    "components": {
      "database": {
        "status": "healthy",
        "connected": true,
        "schemaVersion": 3,
        "latestVersion": 3,
        "needsMigration": false,
        "dataCount": {
          "concepts": 89,
          "patterns": 156
        }
      }
    },
    "intelligence": {
      "status": "ready",
      "dataQuality": "good",
      "conceptCount": 89,
      "patternCount": 156,
      "lastUpdate": "2024-01-15T10:30:00Z"
    },
    "performance": {
      "memory": {
        "heapUsed": 45,
        "heapTotal": 67
      },
      "database": {
        "size": 2.4
      },
      "uptime": 3600
    }
  },
  "message": "System is operational",
  "summary": "All systems operational. 89 concepts, 156 patterns ready."
}
```

#### `get_intelligence_metrics`

Detailed intelligence data analysis.

```typescript
// Input
{
  "includeBreakdown": true
}

// Output
{
  "success": true,
  "metrics": {
    "concepts": {
      "total": 89,
      "breakdown": {
        "byType": {
          "function": 45,
          "class": 23,
          "interface": 21
        },
        "byConfidence": {
          "high": 71,
          "medium": 15,
          "low": 3
        }
      }
    },
    "patterns": {
      "total": 156,
      "breakdown": {
        "byType": {
          "naming": 67,
          "implementation": 34,
          "structural": 28,
          "error_handling": 27
        },
        "byFrequency": {
          "frequent": 45,
          "common": 89,
          "rare": 22
        }
      }
    },
    "quality": {
      "averageConfidence": 0.84,
      "highConfidenceRatio": 0.79,
      "averagePatternFrequency": 8.5
    },
    "timestamps": {
      "lastConceptLearned": "2024-01-15T10:30:00Z",
      "lastPatternLearned": "2024-01-15T10:30:00Z"
    }
  },
  "message": "Intelligence metrics: 89 concepts, 156 patterns"
}
```

#### `get_performance_status`

System performance metrics and optional benchmarking.

```typescript
// Input
{
  "runBenchmark": true
}

// Output
{
  "success": true,
  "performance": {
    "database": {
      "size": {
        "bytes": 2516582,
        "mb": 2.4
      },
      "lastModified": "2024-01-15T10:30:00Z",
      "queryPerformance": {
        "conceptQueryTime": 45,
        "conceptCount": 89,
        "performanceRating": "excellent"
      }
    },
    "memory": {
      "rss": 67,
      "heapUsed": 45,
      "heapTotal": 67,
      "external": 8,
      "unit": "MB"
    },
    "system": {
      "nodeVersion": "v20.10.0",
      "platform": "linux-x64",
      "uptime": 3600
    },
    "benchmark": {
      "conceptQuery": 45,
      "patternQuery": 32,
      "memoryBaseline": 47185920,
      "memoryDelta": 128
    }
  },
  "message": "Performance: DB 2.4MB, Memory 45MB"
}
```

## Advanced MCP Usage

### Tool Composition

AI assistants can combine multiple tools for complex analysis:

```typescript
// AI can automatically compose tools like:
1. analyze_codebase() - Get project overview
2. search_codebase("error handling") - Find error patterns
3. get_pattern_recommendations() - Suggest improvements
4. get_developer_profile() - Check against your preferences
```

### Context-Aware Responses

Tools provide rich context that AI assistants use for better responses:

```typescript
// Instead of generic suggestions:
"Use try-catch for error handling"

// AI gets your patterns and suggests:
"Based on your codebase patterns (85% Result types vs 15% try-catch),
consider using Result<T, E> types for consistency with your UserService and ApiService patterns"
```

### Real-Time Intelligence

File watchers enable real-time intelligence updates:

```typescript
// When you change code:
1. File watcher detects changes
2. Incremental learning updates patterns
3. Next AI conversation has latest intelligence
4. No manual re-learning required
```

## Configuration Options

### Server Configuration

```bash
# Environment variables
export IN_MEMORIA_PORT=8080
export IN_MEMORIA_LOG_LEVEL=info
export IN_MEMORIA_DB_PATH=~/.in-memoria

# Command line options
in-memoria server --port 8080 --debug --log-level debug
```

### Client Configuration

```json
{
  "mcpServers": {
    "in-memoria": {
      "command": "npx",
      "args": ["in-memoria", "server"],
      "env": {
        "IN_MEMORIA_LOG_LEVEL": "debug",
        "IN_MEMORIA_TIMEOUT": "30000"
      },
      "timeout": 30000,
      "retries": 3
    }
  }
}
```

## Troubleshooting MCP Integration

### Common Issues

#### "Server Not Found"

```bash
# Check if In Memoria is installed
in-memoria --version

# Install if missing
npm install -g in-memoria

# Test server manually
in-memoria server --test
```

#### "Connection Timeout"

```bash
# Increase timeout in client config
{
  "timeout": 60000,  // 60 seconds
  "retries": 5
}

# Check system resources
in-memoria metrics
```

#### "Permission Errors"

```bash
# Check file permissions
ls -la ~/.in-memoria/

# Reset permissions
chmod -R 755 ~/.in-memoria/

# Run with debug logging
IN_MEMORIA_LOG_LEVEL=debug in-memoria server
```

### Debug Tools

#### MCP Inspector

```bash
# Use MCP inspector for debugging
npx @modelcontextprotocol/inspector npx in-memoria server
```

#### Manual Testing

```bash
# Test individual tools
curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "method": "get_system_status",
    "params": {}
  }'
```

#### Log Analysis

```bash
# Check server logs
tail -f ~/.in-memoria/logs/server.log

# Check analysis logs
tail -f ~/.in-memoria/logs/analysis.log
```

## Best Practices

### Performance Optimization

1. **Learn Once**: Run `in-memoria learn` once, then use incremental updates
2. **Smart Filtering**: Let In Memoria automatically filter irrelevant files
3. **Resource Monitoring**: Check `in-memoria metrics` for performance insights

### Security Considerations

1. **Local Processing**: All analysis happens locally by default
2. **Permission Model**: Review file access permissions
3. **Audit Logs**: Enable logging for security monitoring

### Team Usage

1. **Shared Intelligence**: Version control `.in-memoria/` directory for team sharing
2. **Consistent Setup**: Use identical MCP configurations across team
3. **Regular Updates**: Schedule periodic re-learning for active projects

---

With MCP integration complete, your AI assistant now has persistent memory and deep understanding of your codebase. Experience the difference of context-aware AI assistance!
