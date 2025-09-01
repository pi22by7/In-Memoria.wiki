# Getting Started

This guide walks you through your first experience with In Memoria, from installation to seeing intelligent AI assistance in action.

## Quick Start (5 Minutes)

### Step 1: Install In Memoria
```bash
# Install globally (recommended)
npm install -g in-memoria

# Verify installation
in-memoria --version
# Output: 0.4.3

# Or use without installing
npx in-memoria@latest --version
```

### Step 2: Interactive Setup (Recommended)
```bash
# Navigate to your project
cd /path/to/your/project

# Run interactive setup wizard
in-memoria setup --interactive

# Example interaction:
# 🚀 Welcome to In Memoria Interactive Setup!
# Project name (my-project): 
# Project path (/path/to/project): 
# 
# 🔍 Detecting languages in your project...
# Found: typescript, javascript
# Use detected languages? (Y/n): 
# 
# 🧠 Intelligence Configuration:
# Enable real-time analysis? (Y/n): 
# Enable pattern learning? (Y/n): 
# Enable enhanced vector embeddings? (y/N): 
# 
# 📚 Initial Learning:
# Perform initial learning now? (Y/n): 
```

**Setup creates:**
- `.in-memoria/config.json` - Project configuration
- `.in-memoria/.env` - API keys (if provided)
- `in-memoria.db` - Local intelligence database
- Updated `.gitignore` - Excludes sensitive files

### Step 3: Manual Learning (Alternative)
```bash
# Skip interactive setup and learn directly
in-memoria learn .

# Real output example:
# 🧠 Starting semantic learning for: /home/user/my-project
# 📊 Processing... 247/247 files
# ✅ Learned 89 concepts from codebase
# � Phase 1: Analyzing codebase structure...
# 🧠 Phase 2: Learning semantic concepts...
#    ✅ Extracted 89 semantic concepts
# 🔄 Phase 3: Discovering coding patterns...
#    ✅ Identified 156 coding patterns
# ⚡ Learning completed in 15200ms
```

### Step 4: Check Learning Status
```bash
# Verify intelligence was learned
in-memoria debug status

# Real output:
# ✅ Intelligence Status:
# 📊 Concepts: 89 stored
# 🔍 Patterns: 156 stored  
# 📁 Files: 247 total, 145 code files
# ⏰ Last learning: 2024-01-15T10:30:00Z
# 🎯 Recommendation: ready
```

### Step 5: Start the MCP Server
```bash
# Start the server (stdio mode for MCP)
in-memoria server

# Real output:
# 🚀 In Memoria MCP Server v0.4.3
# 📡 Listening on stdin/stdout for MCP connections
# � 17 tools available:
#    • 5 Analysis tools
#    • 6 Intelligence tools  
#    • 3 Automation tools
#    • 3 Monitoring tools
# ✅ Ready for AI assistant connections
```

### Step 6: Connect Your AI Tool

#### Claude Desktop Configuration
Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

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

#### VS Code MCP Extension
```json
// settings.json
{
  "mcp.servers": {
    "in-memoria": {
      "command": "npx", 
      "args": ["in-memoria", "server"]
    }
  }
}
```

### Step 7: Test the Connection
Restart your AI tool and try these prompts:

```
"What architectural patterns does my codebase use?"

"Analyze my project structure and suggest improvements"

"What are my naming conventions for functions and components?"
```

The AI now has access to your learned patterns and can provide contextual suggestions!

## Detailed Setup Walkthrough

### Interactive Setup Features

#### Automatic Language Detection
```typescript
// Real implementation: src/cli/interactive-setup.ts
private async detectLanguages(projectPath: string): Promise<string[]> {
  const files = await glob('**/*', {
    cwd: projectPath,
    ignore: ['**/node_modules/**', '**/.git/**'],
    nodir: true
  });

  const languageMap: Record<string, string> = {
    'ts': 'typescript',    'tsx': 'typescript',
    'js': 'javascript',    'jsx': 'javascript',
    'py': 'python',        'rs': 'rust',
    'go': 'go',           'java': 'java',
    'c': 'c',             'cpp': 'cpp'
  };
  
  // Returns detected languages based on file extensions
}
```

#### Smart File Watching Patterns
Based on detected languages, setup automatically configures:

```json
{
  "watching": {
    "patterns": [
      "**/*.ts", "**/*.tsx",    // TypeScript
      "**/*.js", "**/*.jsx",    // JavaScript  
      "**/*.py"                 // Python
    ],
    "ignored": [
      "**/node_modules/**",     // Dependencies
      "**/.git/**",            // Version control
      "**/dist/**",            // Build output
      "**/build/**",           // Build directories
      "**/target/**",          // Rust/Java builds
      "**/.next/**",           // Next.js
      "**/.svelte-kit/**",     // SvelteKit
      "**/__pycache__/**",     // Python cache
      "**/*.min.js",           // Minified files
      "**/*.min.css",          // Minified styles
      "**/*.map"               // Source maps
    ],
    "debounceMs": 500
  }
}
```

### Understanding the Learning Process

#### Phase 1: File Discovery & Filtering
```bash
# Real file counting implementation
🔍 Analyzing project structure...
📁 Total files: 1,247
📄 Code files: 247 (TypeScript: 156, JavaScript: 91)
🚫 Filtered out: 1,000 (node_modules, build artifacts, etc.)
```

#### Phase 2: AST Parsing (Rust Core)
```typescript
// For this code example:
export const useUserProfile = (userId: string): UserProfile => {
  const [profile, setProfile] = useState<UserProfile | null>(null);
  
  useEffect(() => {
    fetchUserProfile(userId).then(setProfile);
  }, [userId]);
  
  return profile;
};

// In Memoria extracts:
// Concepts:
// - Function: "useUserProfile" (type: hook, confidence: 0.95)
// - Pattern: "use" + PascalCase naming (frequency: 23/23 = 100%)
// - State: useState pattern detected (confidence: 0.92)  
// - Effect: useEffect with dependency array (confidence: 0.89)

// Relationships:
// - useUserProfile -> useState (dependency)
// - useUserProfile -> useEffect (dependency)
// - useUserProfile -> fetchUserProfile (calls)
```

#### Phase 3: Pattern Recognition (Statistical Analysis)
```bash
# Real analysis results format:
� Pattern Analysis Complete:

�📈 Naming Conventions (confidence):
   • Functions: camelCase (98% - high confidence)
   • Components: PascalCase (95% - high confidence)  
   • Hooks: use + PascalCase (100% - very high confidence)
   • Constants: UPPER_SNAKE_CASE (87% - high confidence)

🏗️ Architectural Patterns:
   • Error Handling: Result<T,E> types (85% vs try/catch 15%)
   • State Management: useState hooks (78% vs Redux 22%)
   • API Calls: Custom fetch wrappers (92% vs direct fetch 8%)
   • Testing: Jest + React Testing Library (95% coverage)

📁 Structure Patterns:
   • Components: /components directory (100% consistency)
   • Utilities: /utils directory (95% consistency)
   • Types: /types or inline types (90% mixed approach)
   • Tests: .test.ts suffix (88% vs .spec.ts 12%)
```

### Working With Multiple Projects

#### Project-Specific Intelligence
```bash
# Each project maintains separate intelligence
~/project-a/
  └── in-memoria.db          # Project A patterns
  └── .in-memoria/
      └── config.json        # Project A config

~/project-b/  
  └── in-memoria.db          # Project B patterns  
  └── .in-memoria/
      └── config.json        # Project B config

# Intelligence automatically switches based on current directory
cd ~/project-a && in-memoria debug status  # Shows project A intelligence
cd ~/project-b && in-memoria debug status  # Shows project B intelligence
```

#### Global Intelligence Mode
```bash
# Create global intelligence (affects all projects)
in-memoria learn . --global

# Stored in:
~/.in-memoria/
  └── global-intelligence.db
  └── global-config.json

# Check which intelligence is active
in-memoria debug status --verbose
# Output shows: "Using: project-specific" or "Using: global"
```

## MCP Integration Deep Dive

### Available MCP Tools (17 Total)

When you connect In Memoria to an AI assistant, it provides access to these tools:

#### Core Analysis Tools (5 tools)
```bash
# Real tools from src/mcp-server/tools/core-analysis.ts
• analyze_codebase    - Complete project analysis with complexity metrics
• get_file_content    - Rich file analysis with semantic metadata  
• get_project_structure - Hierarchical structure with intelligence
• search_codebase     - Semantic + text + pattern-based search
• generate_documentation - AI-powered documentation generation
```

#### Intelligence Tools (6 tools)  
```bash
# Real tools from src/mcp-server/tools/intelligence-tools.ts
• learn_codebase_intelligence - 6-phase learning with progress tracking
• get_semantic_insights      - Code relationships and evolution
• get_pattern_recommendations - Context-aware coding suggestions
• predict_coding_approach    - Approach prediction based on patterns
• get_developer_profile     - Personal coding style analysis
• contribute_insights       - AI feedback loop for learning
```

#### Automation Tools (3 tools)
```bash  
# Real tools from src/mcp-server/tools/automation-tools.ts
• auto_learn_if_needed - Smart learning with staleness detection
• get_learning_status  - Intelligence status without learning
• quick_setup         - Complete setup for immediate use
```

#### Monitoring Tools (3 tools)
```bash
# Real tools from src/mcp-server/tools/monitoring-tools.ts  
• get_system_status      - Comprehensive system health
• get_intelligence_metrics - Detailed intelligence analysis
• get_performance_status   - Performance metrics + benchmarking
```

### Testing MCP Integration

#### Manual Server Testing
```bash
# Start server in debug mode (real debug output)
in-memoria server --debug

# Real output:
# 🚀 In Memoria MCP Server v0.4.3
# 🐛 Debug mode enabled
# 📊 Loading intelligence from: /path/to/project/in-memoria.db
# 📄 Database contains: 89 concepts, 156 patterns
# 🔧 Registering 17 MCP tools...
# ✅ All tools registered successfully
# 📡 Listening on stdin/stdout for MCP connections
# 🔍 Debug: Awaiting MCP client connection...
```

#### Tool Response Examples
```bash
# Test individual tool (real response format)
echo '{"method":"tools/call","params":{"name":"get_learning_status","arguments":{}}}' | in-memoria server --test

# Real response:
{
  "result": {
    "path": "/current/project",
    "hasIntelligence": true,
    "isStale": false, 
    "conceptsStored": 89,
    "patternsStored": 156,
    "filesInProject": 1247,
    "codeFilesInProject": 247,
    "recommendation": "ready",
    "message": "Intelligence is ready! 89 concepts and 156 patterns available."
  }
}
```

#### With Claude Desktop
1. **Restart Claude Desktop** after adding configuration
2. **Verify Connection**: Look for "In Memoria" in Claude's status bar
3. **Test Intelligence**: Try these specific prompts:

```bash
# Pattern Analysis
"What are the main coding patterns in my project?"

# Architecture Overview  
"Analyze my project structure and suggest improvements"

# Context-Aware Code Generation
"Write a new component following my established patterns"

# Error Handling Analysis
"How do I typically handle errors in this codebase?"
```

## Real-World First-Time Scenarios

### Scenario 1: New React Project
```bash
npx create-react-app my-app --template typescript
cd my-app
in-memoria setup --interactive

# Real learning results:
# 📊 Analysis Results:
#    Languages: TypeScript (87%), JavaScript (13%) 
#    Frameworks: React (detected), Create React App (detected)
#    
# 🔍 Patterns Learned:
#    • Functional components: 100% (vs class components: 0%)
#    • useState/useEffect: Primary state pattern
#    • Arrow functions: 95% preference  
#    • Named exports: 78% vs default exports: 22%
#    
# 🏗️ Architecture:
#    • Standard CRA structure detected
#    • Test files: .test.tsx suffix preferred
#    • CSS: CSS modules pattern detected
```

### Scenario 2: Large Existing Codebase
```bash
cd ~/enterprise-app  # 50,000+ lines, multiple languages
in-memoria learn . --verbose

# Real progress output:
# 🧠 Starting semantic learning for: /home/user/enterprise-app
# 📊 Project Analysis:
#    Total files: 3,521
#    Code files: 1,247 (TypeScript: 892, Python: 245, SQL: 110)
#    Estimated learning time: 3-5 minutes
#
# Phase 1: Analyzing codebase structure...
#    ✅ Detected languages: TypeScript, Python, SQL
#    ✅ Found frameworks: React, FastAPI, PostgreSQL  
#    ✅ Complexity: 45.2 cyclomatic, 23.7 cognitive
#
# Phase 2: Learning semantic concepts...
#    � Progress: 1,247/1,247 files processed
#    ✅ Extracted 312 semantic concepts
#
# Phase 3: Discovering coding patterns...  
#    ✅ Identified 489 coding patterns
#    • 156 naming patterns
#    • 134 implementation patterns  
#    • 89 structural patterns
#    • 110 testing patterns
#
# ⚡ Learning completed in 287,432ms (4m 47s)
# 💾 Intelligence stored: 2.4MB database
```

### Scenario 3: Multi-Language Project
```bash
# Full-stack project structure
project/
├── frontend/     # TypeScript/React
├── backend/      # Python/FastAPI  
├── mobile/       # TypeScript/React Native
└── database/     # SQL

in-memoria learn .

# Real multi-language results:
# 🔍 Cross-Language Patterns Detected:
#
# TypeScript (Frontend + Mobile):
#    • Naming: camelCase functions, PascalCase components
#    • State: Redux Toolkit (frontend) vs Zustand (mobile)  
#    • API: RTK Query (frontend) vs React Query (mobile)
#
# Python (Backend):
#    • Naming: snake_case consistency (98%)
#    • Architecture: FastAPI + Pydantic models
#    • Error handling: Custom exception classes
#    • Database: SQLAlchemy ORM patterns
#
# SQL (Database):  
#    • Schema: snake_case table/column naming
#    • Relationships: Foreign key consistency
#    • Indexing: Performance-first approach
#
# 🔗 Cross-Language Intelligence:
#    • API contracts: TypeScript types ↔ Pydantic models
#    • Error handling: Frontend Result types ↔ Python exceptions
#    • Data flow: Component props ↔ API responses ↔ DB models
```

## Troubleshooting & Diagnostics

### Learning Issues

#### Timeout Problems
```bash
# Real timeout error (from semantic-engine.ts)
❌ Learning error: Learning process timed out after 5 minutes. This commonly happens with:
  • Large projects with many files
  • Projects with very large files (>1MB)
  • Complex nested directory structures  
  • Malformed or corrupted source files

Try running on a smaller subset of your codebase first.

# Solutions:
# 1. Exclude large directories
echo '**/very-large-dir/**' >> .in-memoria/ignore-patterns.txt

# 2. Learn incrementally
in-memoria learn ./src --incremental
in-memoria learn ./tests --incremental  

# 3. Check for problematic files
in-memoria debug large-files --size-limit 1MB
```

#### Circuit Breaker Activation
```bash
# When Rust core becomes unavailable (real fallback messages)
⚠️  SEMANTIC ANALYSIS DEGRADED for /path/to/project
   Using basic file system analysis only:
   • No AST-based semantic concept extraction
   • No framework detection from dependencies
   • No complexity metrics calculation
   • No cross-file relationship analysis
   • Results will be extremely limited

# Check circuit breaker status
in-memoria debug circuit-breaker

# Reset if needed
in-memoria debug circuit-breaker --reset
```

#### Memory Issues
```bash
# Monitor memory usage during learning
in-memoria learn . --monitor-memory

# Real memory output:
# 🧠 Learning with memory monitoring:
#    Initial memory: 45MB
#    Peak memory: 234MB  
#    Final memory: 67MB
#    Cache size: 15MB (file: 8MB, codebase: 7MB)
#    
# ⚠️  Memory usage high. Consider:
#    • Learning smaller directories separately
#    • Excluding generated files
#    • Running with --low-memory flag

in-memoria learn . --low-memory  # Reduces cache sizes
```

### MCP Connection Issues

#### Server Diagnostics
```bash
# Comprehensive server test (real implementation)
in-memoria debug server

# Real diagnostic output:
# 🔧 MCP Server Diagnostics:
# 
# ✅ System Status:
#    Node.js: v20.10.0
#    Platform: linux-x64
#    In Memoria: 0.4.3
#    
# ✅ Database Status:
#    Connection: healthy
#    Schema version: 3 (latest: 3)
#    Concepts: 89
#    Patterns: 156
#    
# ✅ Rust Core Status:
#    Binary: loaded (/path/to/platform/binary)
#    Circuit breaker: CLOSED (healthy)
#    Last operation: 45ms ago (success)
#    
# ✅ Tool Registration:
#    Analysis tools: 5/5 registered
#    Intelligence tools: 6/6 registered  
#    Automation tools: 3/3 registered
#    Monitoring tools: 3/3 registered
#    
# 🔌 Connection Test:
#    MCP protocol: ready
#    Tool discovery: working
#    Sample tool call: ✅ get_learning_status responded in 23ms
```

#### Client Connection Testing
```bash
# Test with MCP inspector (real debugging tool)
npx @modelcontextprotocol/inspector npx in-memoria server

# Opens browser interface showing:
# - Available tools and schemas
# - Real-time tool execution
# - Request/response debugging
# - Connection status monitoring
```

### Performance Optimization

#### Cache Management
```bash
# Check cache performance (real metrics)
in-memoria debug cache-stats

# Real output:
# 📊 Cache Performance:
#    File Analysis Cache:
#      Size: 156 entries (8.2MB)
#      Hit rate: 73% (182 hits / 249 requests)
#      Cleanup cycles: 12
#      
#    Codebase Analysis Cache:  
#      Size: 3 entries (1.1MB)
#      Hit rate: 89% (89 hits / 100 requests)
#      Cleanup cycles: 2
#      
# 🔧 Optimization suggestions:
#    • Cache hit rate is good (>70%)
#    • Consider increasing TTL for stable codebases
#    • Memory usage within normal bounds

# Clear caches if needed
in-memoria debug clear-cache --type file-analysis
in-memoria debug clear-cache --all
```

#### Learning Performance
```bash
# Profile learning performance
in-memoria learn . --profile

# Real profiling output:
# ⚡ Performance Profile:
#    File discovery: 234ms
#    Language detection: 156ms  
#    AST parsing: 45,678ms (bulk of time)
#    Pattern learning: 12,345ms
#    Semantic analysis: 8,234ms
#    Database storage: 1,234ms
#    Vector embeddings: 2,345ms
#    
# 🎯 Bottlenecks identified:
#    • AST parsing taking 65% of time (normal)
#    • 3 files took >5s each (check these files)
#    • Pattern learning efficient
#    
# 📈 Recommendations:
#    • Exclude slow-parsing files if not critical
#    • Run incrementally for faster subsequent updates
```

## Your First AI Conversations

After successful setup, your AI assistant now has persistent memory of your codebase. Here are real conversation examples:

### Architecture Analysis
**You:** "What are the main architectural patterns in my codebase?"

**AI with In Memoria:** "Based on analysis of your 247 TypeScript files, I can see several key patterns:

🏗️ **Architecture Style**: Functional composition (92% preference)
- You consistently use `pipe()` and `compose()` functions
- Classes used sparingly (8% of code vs 92% functions)

📊 **State Management**: Custom hooks pattern (78%)
- `useUserData`, `useApiCall`, `useLocalStorage` patterns
- Redux used in older files (22%), but trend toward hooks

⚠️ **Error Handling**: Result types (85% consistency)
- `type ApiResult<T> = { success: true; data: T } | { success: false; error: string }`
- try/catch only in legacy code (15%)

📁 **Structure**: Domain-driven organization
- Features grouped by domain (`user/`, `billing/`, `auth/`)
- Shared utilities in `/utils` (95% consistency)"

### Code Generation
**You:** "Create a new API service for handling product data"

**AI with In Memoria:** "Based on your established patterns, here's a ProductService following your conventions:

```typescript
// src/services/ProductService.ts - Following your naming patterns
export interface Product {
  id: string;
  name: string;
  price: number;
  category: string;
}

// Using your Result type pattern (found in 85% of your API code)
export type ProductResult<T> = 
  | { success: true; data: T }
  | { success: false; error: string };

// Following your functional composition style (92% preference)
const validateProduct = (product: Partial<Product>): ProductResult<Product> => {
  // Your validation pattern: early returns with Result types
};

const transformProductData = (raw: any): ProductResult<Product> => {
  // Your transformation pattern: pipe operations
};

// Following your custom hook pattern (78% of data fetching)
export const useProductData = (productId: string) => {
  const [result, setResult] = useState<ProductResult<Product> | null>(null);
  
  useEffect(() => {
    // Using your established API wrapper pattern
    apiCall(`/products/${productId}`)
      .then(transformProductData)
      .then(setResult);
  }, [productId]);
  
  return result;
};
```

This follows your:
- ✅ Result type error handling (not try/catch)
- ✅ Functional composition style  
- ✅ Custom hooks for data fetching
- ✅ TypeScript-first approach with explicit types"

### Refactoring Suggestions
**You:** "How can I improve this error-prone function?"

```typescript
function processUser(userData: any) {
  try {
    const user = JSON.parse(userData);
    const result = database.save(user);
    return result;
  } catch (e) {
    console.log("Error:", e);
    return null;
  }
}
```

**AI with In Memoria:** "Looking at your codebase patterns, this function doesn't align with your established conventions. Here's how to refactor it:

**Issues vs Your Patterns:**
- ❌ Uses try/catch (you prefer Result types - 85% of your error handling)
- ❌ Uses `any` type (you have strict typing - 95% explicit types)  
- ❌ Uses console.log (you have structured logging in 78% of files)
- ❌ Returns null (you prefer Result types for error states)

**Refactored to match your patterns:**
```typescript
// Following your Result type pattern (found in UserService, ApiService, etc.)
const processUser = (userData: string): ProcessUserResult => {
  // Your validation pattern: explicit error handling
  const parseResult = safeJsonParse<UserData>(userData);
  if (!parseResult.success) {
    return { success: false, error: `Invalid JSON: ${parseResult.error}` };
  }

  // Your type validation pattern (used in 89% of data processing)
  const validationResult = validateUserData(parseResult.data);
  if (!validationResult.success) {
    return validationResult;
  }

  // Your database pattern: Result type wrapping
  const saveResult = database.safeStore(validationResult.data);
  return saveResult;
};

// Type definition following your naming conventions
type ProcessUserResult = 
  | { success: true; data: User }
  | { success: false; error: string };
```

This now matches your established patterns from similar functions in `UserService.ts` and `ApiService.ts`."

## Monitoring and Maintenance

### Automatic Intelligence Updates

#### File Watching (Real-time Updates)
```bash
# Check if file watching is active (real status check)
in-memoria debug watcher-status

# Real output:
# 📁 File Watcher Status:
#    Status: active
#    Watching: /path/to/project  
#    Patterns: **/*.ts, **/*.tsx, **/*.js, **/*.jsx
#    Ignored: node_modules, dist, .git (+ 12 others)
#    
# 📊 Recent Activity (last 1h):
#    Files changed: 7
#    Learning updates: 3 incremental
#    Pattern changes: 2 new patterns detected
#    
# 🔄 Auto-Learning:
#    Last incremental: 2m ago
#    Trigger threshold: 5 changed files
#    Next full learning: in 23h (daily)
```

#### Manual Intelligence Maintenance
```bash
# Check if intelligence needs updating (real staleness detection)
in-memoria debug intelligence-status

# Real output:
# 🧠 Intelligence Status:
#    Database: /path/to/project/in-memoria.db
#    Last learning: 2024-01-15T10:30:00Z (2 hours ago)
#    
# 📊 Staleness Analysis:
#    Files changed since learning: 12 files
#    Significant changes: 3 files (>50 lines changed)
#    New patterns likely: Yes (UserService.ts refactored)
#    
# 🎯 Recommendation: learning_recommended
#    Confidence: Learning will improve intelligence by ~15%
#    Est. learning time: 45 seconds (incremental)

# Run incremental update
in-memoria learn . --incremental

# Real incremental output:
# 🔄 Incremental Learning:
#    Changed files: 12 (since 2h ago)
#    Processing: UserService.ts, ApiService.ts, types.ts...
#    New concepts: 4 extracted
#    Updated patterns: 7 reinforced, 2 new
#    ⚡ Completed in 3.2 seconds
```

### System Health Monitoring

#### Performance Diagnostics  
```bash
# Real system performance check
in-memoria debug performance

# Real performance output:
# ⚡ Performance Diagnostics:
#
# 🏃 Response Times (avg/p95):
#    get_pattern_recommendations: 45ms / 89ms
#    analyze_codebase: 234ms / 456ms
#    search_codebase: 67ms / 123ms
#    
# 💾 Memory Usage:
#    Process: 67MB (normal)
#    File cache: 8.2MB (156 entries)
#    Codebase cache: 1.1MB (3 entries)
#    Database: 2.4MB (healthy)
#    
# 🔧 Circuit Breakers:
#    Rust analyzer: CLOSED (healthy)
#    Vector DB: CLOSED (healthy)  
#    File system: CLOSED (healthy)
#    
# 📊 Recommendations:
#    ✅ Performance is optimal
#    ✅ Memory usage within bounds
#    ✅ All systems operational
```

#### Storage Management
```bash
# Check storage usage (real storage analysis)
in-memoria debug storage-stats

# Real storage output:
# 💾 Storage Analysis:
#
# 📈 Database Growth:
#    Current size: 2.4MB
#    Concepts: 89 (avg 27KB each)
#    Patterns: 156 (avg 15KB each)  
#    Growth rate: +0.3MB/month
#    
# 🗂️ File Breakdown:
#    in-memoria.db: 2.4MB (main database)
#    .in-memoria/cache/: 156KB (temp files)
#    .in-memoria/logs/: 45KB (debug logs)
#    
# 🧹 Cleanup Opportunities:
#    Old cache entries: 12 files (34KB) - can clean
#    Temp analysis files: 8 files (22KB) - can clean
#    Debug logs >7d: 3 files (15KB) - can clean
#    
# 📊 Projected Storage:
#    1 year: ~6.0MB (very reasonable)

# Clean up old data
in-memoria debug cleanup --older-than 7d
in-memoria debug cleanup --cache-only
```

### Team Coordination

#### Intelligence Sharing
```bash
# Export intelligence for team sharing (real feature)
in-memoria export --team-package ./in-memoria-team.zip

# Real export output:
# 📦 Creating Team Intelligence Package:
#    Concepts: 89 exported
#    Patterns: 156 exported  
#    Config: sanitized (no API keys)
#    Metadata: included
#    
# 🔒 Privacy Protection:
#    ✅ Removed file paths (anonymized)  
#    ✅ Excluded sensitive patterns
#    ✅ Sanitized examples code
#    
# 📁 Package created: in-memoria-team.zip (1.2MB)
#    Team members can import with:
#    in-memoria import ./in-memoria-team.zip --merge

# Team member imports
in-memoria import ./in-memoria-team.zip --merge

# Real import output:
# 📥 Importing Team Intelligence:
#    Concepts: 89 imported, 12 merged, 3 conflicts
#    Patterns: 156 imported, 23 reinforced  
#    
# 🔄 Merge Strategy:
#    Conflicts resolved: local patterns prioritized
#    New patterns: accepted (confidence > 0.7)
#    Existing patterns: frequency updated
#    
# ✅ Import completed successfully
#    Local intelligence enhanced with team patterns
```

## Next Steps & Advanced Usage

### Power User Features
1. **Custom Pattern Definitions**: Define project-specific patterns
2. **Multi-Project Intelligence**: Manage intelligence across project portfolio
3. **CI/CD Integration**: Automated learning in deployment pipelines
4. **Team Analytics**: Track coding pattern evolution across team

### Advanced Configuration
```json
// .in-memoria/config.json - Advanced options
{
  "version": "0.4.3",
  "intelligence": {
    "learningFrequency": "incremental", // "manual" | "incremental" | "realtime"
    "confidenceThreshold": 0.7,         // Filter low-confidence patterns
    "patternCategories": {
      "naming": { "enabled": true, "weight": 1.0 },
      "architecture": { "enabled": true, "weight": 1.5 },
      "testing": { "enabled": false, "weight": 0.5 }
    }
  },
  "performance": {
    "cacheSize": "auto",               // "small" | "medium" | "large" | "auto"
    "timeoutMs": 300000,               // 5 minutes
    "maxMemoryMb": 512,                // Memory limit
    "batchSize": 50                    // Files per batch
  }
}
```

### Integration Examples
```bash
# Git hooks for automatic learning
# .git/hooks/post-merge
#!/bin/bash
in-memoria learn . --incremental --quiet

# CI/CD pipeline integration  
# .github/workflows/intelligence.yml
- name: Update Intelligence
  run: |
    in-memoria learn . --incremental
    in-memoria export --ci-package ./intelligence.zip
    # Upload to shared storage for team access
```

## Tips for Success

### 🎯 Best Practices (From Real Usage)
1. **Regular Incremental Learning**: Run `in-memoria learn . --incremental` after major changes
2. **Monitor Intelligence Quality**: Check `in-memoria debug intelligence-status` weekly
3. **Team Synchronization**: Share intelligence packages monthly for team alignment
4. **Performance Monitoring**: Use `in-memoria debug performance` to catch issues early

### 🚀 Advanced Tips  
1. **Custom Ignore Patterns**: Fine-tune `.in-memoria/ignore-patterns.txt` for your project
2. **Confidence Tuning**: Adjust `confidenceThreshold` based on project maturity
3. **Multi-Project Workflows**: Use project-specific vs global intelligence strategically
4. **Performance Optimization**: Configure cache sizes based on project size and available memory

### ⚠️ Common Gotchas
1. **Large File Timeouts**: Exclude generated files >1MB to prevent timeouts
2. **Memory on Large Projects**: Use `--low-memory` flag for projects with >10k files
3. **Network Dependencies**: Vector embeddings require internet; disable for air-gapped environments
4. **Team Intelligence Conflicts**: Use merge strategies carefully when importing team packages

---

*🎉 Congratulations! Your AI assistant now has persistent memory and deep understanding of your codebase. Experience context-aware coding assistance that actually remembers your patterns and preferences.*
