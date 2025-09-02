# Architecture Overview

In Memoria uses a sophisticated multi-layered architecture designed for performance, extensibility, and developer experience. This document explains the system design and how components interact.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           AI Tools Layer                                        │
├─────────────────────┬─────────────────────┬─────────────────────┬─────────────┤
│   Claude Desktop    │      VS Code        │     Cursor          │   Others    │
└─────────┬───────────┴─────────┬───────────┴─────────┬───────────┴─────────────┘
          │                     │                     │
          └─────────────────────┼─────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │  Model Context        │
                    │  Protocol (MCP)       │
                    └───────────┬───────────┘
                                │
┌───────────────────────────────▼───────────────────────────────────────────────┐
│                       In Memoria MCP Server                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────┐   │
│  │   17 MCP Tools  │  │  File Watchers  │  │    Circuit Breakers        │   │
│  │   • 5 Analysis  │  │  • Chokidar     │  │    • Timeout Protection    │   │
│  │   • 6 Intel     │  │  • Debounced    │  │    • Graceful Degradation  │   │
│  │   • 3 Auto      │  │  • Smart Filter │  │    • Error Recovery        │   │
│  │   • 3 Monitor   │  └─────────────────┘  └─────────────────────────────┘   │
│  └─────────────────┘  ┌─────────────────┐  ┌─────────────────────────────┐   │
│  ┌─────────────────┐  │ Performance     │  │    Cache Management        │   │
│  │  TypeScript     │  │ • Profiler      │  │    • File Analysis Cache   │   │
│  │  Layer          │  │ • Memoization   │  │    • Codebase Cache        │   │
│  │  • MCP Server   │  │ • Benchmarking  │  │    • TTL-based Cleanup     │   │
│  │  • Validation   │  └─────────────────┘  └─────────────────────────────┘   │
│  └─────────────────┘                                                         │
└───────────┬───────────────────┬───────────────────────┬─────────────────────┘
            │                   │                       │
    ┌───────▼───────┐  ┌────────▼────────┐    ┌─────────▼─────────┐
    │  Pattern      │  │  Semantic       │    │   Storage         │
    │  Engine       │  │  Engine         │    │   Management      │
    │  (TypeScript) │  │  (TypeScript)   │    │   (TypeScript)    │
    └───────┬───────┘  └────────┬────────┘    └─────────┬─────────┘
            │                   │                       │
            └─────────────┬─────┴─────────────────────────┘
                          │
                      ┌───▼────┐
                      │ napi-rs│
                      │Bindings│
                      └───┬────┘
                          │
┌─────────────────────────▼─────────────────────────────────────────────────────┐
│                      Rust Core Engine                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────┐   │
│  │  AST Parser     │  │ Pattern Learner │  │    Semantic Analyzer       │   │
│  │  • Tree-sitter  │  │ • Statistical   │  │    • Concept Extraction    │   │
│  │  • 12 Languages │  │   Analysis      │  │    • Relationship Mapping  │   │
│  │  • Timeout Safe │  │ • ML Algorithms │  │    • 5min Timeout Protect  │   │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────────┘   │
└───────────┬───────────────────┬───────────────────────┬─────────────────────┘
            │                   │                       │
    ┌───────▼───────┐  ┌────────▼────────┐    ┌─────────▼─────────┐
    │   SQLite      │  │   SurrealDB     │    │   File System     │
    │   • Structured│  │   • Vector      │    │   • Smart Caching │
    │     Data      │  │     Search      │    │   • Watch Events  │
    │   • Metadata  │  │   • Semantic    │    │   • Temp Storage  │
    │   • Migration │  │     Embeddings  │    │   • Glob Patterns │
    └───────────────┘  └─────────────────┘    └───────────────────┘
```

## Core Components

### TypeScript Layer (MCP Server)

#### Semantic Engine (`src/engines/semantic-engine.ts`)

```typescript
export class SemanticEngine {
  // Performance caches with TTL
  private fileAnalysisCache = new Map<
    string,
    { result: FileAnalysisResult["concepts"]; timestamp: number }
  >();
  private codebaseAnalysisCache = new Map<
    string,
    { result: CodebaseAnalysisResult; timestamp: number }
  >();
  private readonly CACHE_TTL = 5 * 60 * 1000; // 5 minutes

  constructor(
    private database: SQLiteDatabase,
    private vectorDB: SemanticVectorDB
  ) {
    this.rustCircuitBreaker = createRustAnalyzerCircuitBreaker();

    // Setup periodic cache cleanup
    this.cleanupInterval = setInterval(() => {
      this.cleanupCaches();
    }, 5 * 60 * 1000);
  }
}
```

**Key Features:**

- **Circuit Breaker Protection**: Prevents system hanging with timeout-protected operations
- **Multi-level Caching**: File analysis and codebase analysis caches with TTL
- **Graceful Degradation**: Falls back to pattern-based analysis when Rust core unavailable
- **Memory Management**: Automatic cache cleanup to prevent memory leaks
- **Timeout Protection**: 5-minute timeout for learning operations with clear error messages

#### Pattern Engine (`src/engines/pattern-engine.ts`)

```typescript
export class PatternEngine {
  private rustLearner: InstanceType<typeof PatternLearner>;

  async learnFromCodebase(path: string): Promise<
    Array<{
      id: string;
      type: string;
      content: Record<string, any>;
      frequency: number;
      confidence: number;
      contexts: string[];
      examples: Array<{ code: string }>;
    }>
  > {
    // Statistical pattern learning with error recovery
  }
}
```

**Pattern Types Detected:**

- `camelCase_function_naming` - Function naming conventions
- `PascalCase_class_naming` - Class naming patterns
- `testing` - Test structure patterns (describe/it blocks)
- `api_design` - RESTful API patterns
- `dependency_injection` - DI pattern detection
- `factory`, `singleton`, `observer` - Design patterns

#### Storage Layer (`src/storage/sqlite-db.ts`)

```typescript
export interface SemanticConcept {
  id: string;
  conceptName: string;
  conceptType: string;
  confidenceScore: number;
  relationships: Record<string, any>;
  evolutionHistory: Record<string, any>;
  filePath: string;
  lineRange: { start: number; end: number };
  createdAt: Date;
  updatedAt: Date;
}

export interface DeveloperPattern {
  patternId: string;
  patternType: string;
  patternContent: Record<string, any>;
  frequency: number;
  contexts: string[];
  examples: Record<string, any>[];
  confidence: number;
  createdAt: Date;
  lastSeen: Date;
}
```

### Rust Core Engine

#### Native Bindings (`src/rust-bindings.ts`)

```typescript
// Platform-specific binary loading
function loadNativeBinary() {
  const { platform, arch } = process;

  const platformMap: Record<string, string> = {
    'linux-x64': '@in-memoria/linux-x64',
    'darwin-x64': '@in-memoria/darwin-x64',
    'darwin-arm64': '@in-memoria/darwin-arm64',
    'win32-x64': '@in-memoria/win32-x64'
  };

  // Load platform-specific native module
  return require(packageName);
}

export { SemanticAnalyzer, PatternLearner, AstParser, initCore } from nativeModule;
```

**Supported Platforms:**

- Linux x64 (`@in-memoria/linux-x64`)
- macOS x64 (`@in-memoria/darwin-x64`)
- macOS ARM64 (`@in-memoria/darwin-arm64`)
- Windows x64 (`@in-memoria/win32-x64`)

#### Language Support (Tree-sitter)

**Supported Languages (12):**

- TypeScript/JavaScript (`tree-sitter-typescript`, `tree-sitter-javascript`)
- Python (`tree-sitter-python`)
- Rust (`tree-sitter-rust`)
- Go, Java, C/C++, C#, Svelte, Vue, SQL

### File System Intelligence

#### Smart File Filtering

```typescript
// Automatic exclusion patterns
const ignorePatterns = [
  // Dependencies
  "**/node_modules/**",
  "**/vendor/**",

  // Build outputs
  "**/dist/**",
  "**/build/**",
  "**/target/**",

  // Framework builds
  "**/.next/**",
  "**/.nuxt/**",
  "**/.svelte-kit/**",

  // Caches
  "**/__pycache__/**",
  "**/.cache/**",

  // Generated files
  "**/*.min.js",
  "**/*.min.css",
  "**/*.map",

  // Lock files
  "**/package-lock.json",
  "**/yarn.lock",
  "**/Cargo.lock",
];
```

#### File Watching (`chokidar`)

```typescript
class FileWatcher {
  private chokidar: FSWatcher;
  private debounceMap: Map<string, NodeJS.Timeout>;

  // Debounced change detection
  // Smart filtering to avoid noise
  // Incremental learning triggers
}
```

## Layer-by-Layer Breakdown

### 1. AI Tools Layer

**Purpose**: Client applications that consume In Memoria intelligence

**Components**:

- Claude Desktop, VS Code, Cursor, custom tools
- MCP client implementations
- User interfaces and interaction models

**Communication**: MCP protocol over stdio/HTTP

### 2. MCP Server Layer (TypeScript)

**Purpose**: Interface between AI tools and intelligence engines

#### Core Components

##### MCP Tools (17 Tools)

```typescript
// Tool categories:
export const toolCategories = {
  analysis: ["analyze_codebase", "get_file_content", "get_project_structure"],
  intelligence: ["get_pattern_recommendations", "predict_coding_approach"],
  search: ["search_codebase", "get_semantic_insights"],
  learning: ["learn_codebase_intelligence", "contribute_insights"],
  system: ["get_system_status", "get_performance_status"],
};
```

##### Intelligence Orchestrator

```typescript
class IntelligenceOrchestrator {
  private patternEngine: PatternEngine;
  private semanticEngine: SemanticEngine;
  private rustCore: RustBindings;

  async orchestrateAnalysis(
    request: AnalysisRequest
  ): Promise<IntelligenceResult> {
    // Coordinate between TypeScript and Rust layers
    // Handle error recovery and performance optimization
    // Manage concurrent operations
  }
}
```

##### File Watchers

```typescript
// Real-time file system monitoring
class FileWatcher {
  private chokidar: FSWatcher;
  private debounceMap: Map<string, NodeJS.Timeout>;

  startWatching(path: string): void {
    // Debounced file change detection
    // Smart filtering to avoid noise
    // Incremental learning triggers
  }
}
```

### 3. Engine Layer (Rust Core)

**Purpose**: High-performance analysis and pattern learning

#### Core Engines

##### AST Parser Engine

```rust
pub struct ASTParser {
    parsers: HashMap<Language, Parser>,
    timeout_duration: Duration,
    max_file_size: usize,
}

impl ASTParser {
    pub async fn parse_file(&mut self, path: &str) -> Result<AST, ParseError> {
        // Timeout-protected parsing
        // Language detection and parser selection
        // Memory-efficient AST construction
    }
}
```

##### Pattern Learning Engine

```rust
pub struct PatternLearner {
    frequency_maps: HashMap<PatternType, FrequencyMap>,
    classifiers: HashMap<String, Classifier>,
    confidence_threshold: f64,
}

impl PatternLearner {
    pub fn learn_patterns(&mut self, ast: &AST) -> Vec<Pattern> {
        // Statistical pattern extraction
        // Confidence scoring
        // Incremental learning updates
    }
}
```

##### Semantic Analysis Engine

```rust
pub struct SemanticAnalyzer {
    concept_graph: Graph<Concept, Relationship>,
    embedding_cache: LRUCache<String, Embedding>,
    timeout_manager: TimeoutManager,
}

impl SemanticAnalyzer {
    pub async fn analyze_semantics(&mut self, ast: &AST) -> Result<Vec<Concept>, AnalysisError> {
        // Concept extraction with timeout protection
        // Relationship mapping
        // Semantic similarity calculation
    }
}
```

### 4. Storage Layer

**Purpose**: Persistent data storage and retrieval

#### SQLite (Structured Data)

```sql
-- Core schema for patterns and metadata
CREATE TABLE patterns (
    id INTEGER PRIMARY KEY,
    project_hash TEXT NOT NULL,
    pattern_type TEXT NOT NULL,
    pattern_data JSON NOT NULL,
    frequency INTEGER NOT NULL,
    confidence REAL NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_patterns_project ON patterns(project_hash);
CREATE INDEX idx_patterns_type ON patterns(pattern_type);
```

#### SurrealDB (Vector Storage)

```typescript
// Semantic search and vector operations
interface VectorDatabase {
  store_embedding(concept: string, embedding: number[]): Promise<void>;
  similarity_search(
    query_embedding: number[],
    limit: number
  ): Promise<SearchResult[]>;
  update_relationships(from: string, to: string, weight: number): Promise<void>;
}
```

## Data Flow Architecture

### Learning Pipeline (Actual Implementation)

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ File System     │───▶│ Smart File      │───▶│ Language        │
│ • chokidar      │    │ Filter          │    │ Detection       │
│ • debounced     │    │ • node_modules  │    │ • .ts/.js/.py   │
│ • watch events  │    │ • dist/build    │    │ • tree-sitter   │
└─────────────────┘    │ • cache dirs    │    │ selection       │
                       └─────────────────┘    └─────────────────┘
                                                        │
┌─────────────────┐    ┌─────────────────┐             │
│ Circuit Breaker │◄───│ Rust Core       │◄────────────┘
│ • 5min timeout  │    │ • AST Parser    │
│ • error recovery│    │ • Tree-sitter   │
│ • fallback mode │    │ • napi-rs       │
└─────────────────┘    └─────────────────┘
          │                      │
          ▼                      ▼
┌─────────────────┐    ┌─────────────────┐
│ Fallback        │    │ Pattern Learner │
│ Analysis        │    │ • Statistical   │
│ • regex patterns│    │ • ML algorithms │
│ • basic concepts│    │ • confidence    │
│ • reduced acc.  │    │   scoring       │
└─────────────────┘    └─────────────────┘
          │                      │
          └─────────┬────────────┘
                    │
                    ▼
          ┌─────────────────┐
          │ Storage Layer   │
          │ • SQLite DB     │
          │ • Vector DB     │
          │ • Migrations    │
          └─────────────────┘
```

### Query Pipeline (MCP Tool Execution)

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ AI Tool         │───▶│ MCP Server      │───▶│ Input           │
│ • Claude        │    │ • Tool routing  │    │ Validation      │
│ • VS Code       │    │ • Schema        │    │ • Zod schemas   │
│ • Cursor        │    │   validation    │    │ • Parameter     │
└─────────────────┘    └─────────────────┘    │   checking      │
                                             └─────────────────┘
                                                        │
┌─────────────────┐    ┌─────────────────┐             │
│ Response        │◄───│ Tool Execution  │◄────────────┘
│ Formatting      │    │ • Core Analysis │
│ • JSON output   │    │ • Intelligence  │
│ • Error details │    │ • Automation    │
│ • Progress info │    │ • Monitoring    │
└─────────────────┘    └─────────────────┘
          │                      │
          │              ┌───────▼────────┐
          │              │ Cache Check    │
          │              │ • File cache   │
          │              │ • Codebase     │
          │              │   cache        │
          │              │ • TTL: 5min    │
          │              └───────┬────────┘
          │                      │
          │              ┌───────▼────────┐
          │              │ Database       │
          │              │ Query          │
          │              │ • SQLite       │
          │              │ • Vector DB    │
          │              │ • Joins        │
          │              └────────────────┘
          │
          ▼
┌─────────────────┐
│ AI Tool         │
│ Response        │
│ • Rich context  │
│ • Metadata      │
│ • Examples      │
└─────────────────┘
```

## Performance Architecture (Real Implementation)

### Circuit Breaker System

```typescript
// Actual circuit breaker implementation
export function createRustAnalyzerCircuitBreaker(): CircuitBreaker {
  return new CircuitBreaker({
    timeout: 30000, // 30 second timeout
    errorThreshold: 3, // 3 failures trigger open
    monitoringPeriod: 60000, // 1 minute monitoring
    halfOpenMaxCalls: 1, // Test with 1 call when half-open
    resetTimeout: 30000, // 30 seconds before retry
  });
}

export class CircuitBreaker {
  async execute<T>(
    operation: () => Promise<T>,
    fallback?: () => Promise<T>
  ): Promise<T> {
    // Actual circuit breaker logic with fallback support
    if (this.state === CircuitState.Open && fallback) {
      return await fallback();
    }
    // ... circuit breaker implementation
  }
}
```

### Caching Strategy (Implemented)

```typescript
export class SemanticEngine {
  // Actual cache implementation
  private fileAnalysisCache = new Map<
    string,
    {
      result: FileAnalysisResult["concepts"];
      timestamp: number;
    }
  >();

  private codebaseAnalysisCache = new Map<
    string,
    {
      result: CodebaseAnalysisResult;
      timestamp: number;
    }
  >();

  private readonly CACHE_TTL = 5 * 60 * 1000; // 5 minutes

  async analyzeFileContent(
    filePath: string,
    content: string
  ): Promise<FileAnalysisResult["concepts"]> {
    // Content-based cache key with hash
    const contentHash = this.hashString(content);
    const cacheKey = `file:${filePath}:${contentHash}`;

    // Check cache first
    const cached = this.fileAnalysisCache.get(cacheKey);
    if (cached && Date.now() - cached.timestamp < this.CACHE_TTL) {
      return cached.result;
    }

    // ... analysis and cache storage
  }

  // Automatic cleanup to prevent memory leaks
  private cleanupCaches(): void {
    const now = Date.now();

    for (const [key, cached] of this.fileAnalysisCache.entries()) {
      if (now - cached.timestamp >= this.CACHE_TTL) {
        this.fileAnalysisCache.delete(key);
      }
    }
    // ... cleanup codebase cache
  }
}
```

### Memory Management

```typescript
// Actual memory monitoring implementation
export class SemanticEngine {
  constructor(database: SQLiteDatabase, vectorDB: SemanticVectorDB) {
    // Setup periodic cache cleanup
    this.cleanupInterval = setInterval(() => {
      this.cleanupCaches();
    }, 5 * 60 * 1000); // Every 5 minutes
  }

  cleanup(): void {
    // Prevent process hanging (actual cleanup)
    if (this.cleanupInterval) {
      clearInterval(this.cleanupInterval);
      this.cleanupInterval = null;
    }

    // Clear caches to free memory
    this.fileAnalysisCache.clear();
    this.codebaseAnalysisCache.clear();
  }

  getCacheStats(): {
    fileCache: { size: number; hitRate?: number };
    codebaseCache: { size: number; hitRate?: number };
  } {
    // Cache monitoring
    return {
      fileCache: { size: this.fileAnalysisCache.size },
      codebaseCache: { size: this.codebaseAnalysisCache.size },
    };
  }
}
```

### Timeout Protection (Implemented)

```typescript
// Actual timeout implementation for learning
async learnFromCodebase(path: string): Promise<SemanticConcept[]> {
  try {
    // 5-minute timeout with detailed error messages
    const concepts = await Promise.race([
      this.rustAnalyzer!.learnFromCodebase(path),
      new Promise<never>((_, reject) => {
        setTimeout(() => {
          reject(new Error(
            'Learning process timed out after 5 minutes. This commonly happens with:\n' +
            '  • Large projects with many files\n' +
            '  • Projects with very large files (>1MB)\n' +
            '  • Complex nested directory structures\n' +
            '  • Malformed or corrupted source files\n\n' +
            'Try running on a smaller subset of your codebase first.'
          ));
        }, 300000); // 5 minutes
      })
    ]);

    return concepts;
  } catch (error) {
    // Specific error handling for different failure types
    if (error.message.includes('timeout')) {
      throw error; // Preserve timeout context
    }
    return []; // Graceful degradation
  }
}
```

## Reliability Architecture (Real Implementation)

### Error Recovery & Fallback Systems

```typescript
// Actual fallback analysis implementation
private async fallbackAnalysis(path: string): Promise<CodebaseAnalysisResult> {
  console.warn('⚠️  SEMANTIC ANALYSIS DEGRADED for', path);
  console.warn('   Using basic file system analysis only:');
  console.warn('   • No AST-based semantic concept extraction');
  console.warn('   • No framework detection from dependencies');
  console.warn('   • No complexity metrics calculation');

  return {
    languages: ['analysis_failed'], // Explicitly indicates failure
    frameworks: [], // Honest that framework detection failed
    complexity: {
      cyclomatic: -1, // -1 indicates "could not calculate"
      cognitive: -1,  // vs 0 which means "no complexity"
      lines: 0
    },
    concepts: [], // Empty but user knows why from warnings
    analysisStatus: 'degraded' as const,
    errors: ['Rust analyzer unavailable']
  };
}

// Pattern-based fallback for file analysis
private fallbackFilePatternAnalysis(content: string, filePath: string): PatternResult[] {
  const patterns: PatternResult[] = [];

  // Check for naming conventions using regex
  if (/function\s+[a-z][a-zA-Z]*/.test(content)) {
    patterns.push({
      type: 'camelCase_function_naming',
      description: 'Functions use camelCase naming convention',
      confidence: 0.8 // Lower confidence for fallback
    });
  }

  // Be explicit about limitations
  if (patterns.length === 0) {
    console.warn(`⚠️  No concepts detected using fallback analysis for ${filePath}`);
    console.warn('   This may indicate:');
    console.warn('   • File uses patterns not detectable by regex');
    console.warn('   • File contains complex syntax requiring AST parsing');
  }

  return patterns;
}
```

### Database Migration System

```typescript
// Actual database migration implementation
export class DatabaseMigrator {
  constructor(private db: Database.Database) {}

  needsMigration(): boolean {
    const currentVersion = this.getCurrentVersion();
    const latestVersion = this.getLatestVersion();
    return currentVersion < latestVersion;
  }

  migrate(): void {
    const currentVersion = this.getCurrentVersion();
    const latestVersion = this.getLatestVersion();

    console.log(
      `Migrating database from version ${currentVersion} to ${latestVersion}`
    );

    // Run each migration in sequence
    for (
      let version = currentVersion + 1;
      version <= latestVersion;
      version++
    ) {
      console.log(`Running migration ${version}...`);
      this.runMigration(version);
      this.setCurrentVersion(version);
    }

    console.log("Database migration completed successfully");
  }
}
```

## Platform Architecture (Cross-Platform Support)

### Native Binary Distribution

```json
// package.json - Actual platform configuration
{
  "optionalDependencies": {
    "@in-memoria/darwin-arm64": "0.4.3",
    "@in-memoria/darwin-x64": "0.4.3",
    "@in-memoria/linux-x64": "0.4.3",
    "@in-memoria/win32-x64": "0.4.3"
  }
}
```

### Platform Detection & Loading

```typescript
// Actual platform-specific binary loading
function loadNativeBinary() {
  const { platform, arch } = process;

  // Platform mapping
  const platformMap: Record<string, string> = {
    "linux-x64": "@in-memoria/linux-x64",
    "darwin-x64": "@in-memoria/darwin-x64",
    "darwin-arm64": "@in-memoria/darwin-arm64",
    "win32-x64": "@in-memoria/win32-x64",
  };

  const platformKey = `${platform}-${arch}`;
  const packageName = platformMap[platformKey];

  if (!packageName) {
    throw new Error(
      `Unsupported platform: ${platform}-${arch}. ` +
        `Supported platforms: ${Object.keys(platformMap).join(", ")}`
    );
  }

  try {
    return require(packageName);
  } catch (error) {
    // Fallback to local development path
    try {
      return require("../rust-core/index.js");
    } catch (fallbackError) {
      throw new Error(
        `Failed to load native binary for ${platformKey}. ` +
          `Please ensure ${packageName} is installed.`
      );
    }
  }
}
```

### Build System (napi-rs)

```javascript
// scripts/build-platform-packages.js - Actual build configuration
const platforms = [
  { name: "linux-x64", target: "x86_64-unknown-linux-gnu" },
  { name: "darwin-x64", target: "x86_64-apple-darwin" },
  { name: "darwin-arm64", target: "aarch64-apple-darwin" },
  { name: "win32-x64", target: "x86_64-pc-windows-msvc" },
];

// Build for each platform
for (const platform of platforms) {
  console.log(`Building for ${platform.name}...`);
  execSync(`npm run build:rust -- --target ${platform.target}`);

  // Create platform-specific package
  const packageDir = `npm/${platform.name}`;
  // ... package generation logic
}
```

## Monitoring & Diagnostics (Implemented)

### Performance Profiling

```typescript
// Actual performance monitoring implementation
export class PerformanceOptimizer {
  private static metrics = new Map<string, PerformanceMetric>();

  static timeAsync<T>(operation: string, fn: () => Promise<T>): Promise<T> {
    return globalProfiler.timeAsync(operation, fn);
  }

  static memoize<TArgs extends any[], TReturn>(
    fn: (...args: TArgs) => TReturn,
    keyGenerator: (...args: TArgs) => string
  ): (...args: TArgs) => TReturn {
    const cache = new Map<string, TReturn>();

    return (...args: TArgs): TReturn => {
      const key = keyGenerator(...args);

      if (cache.has(key)) {
        return cache.get(key)!;
      }

      const result = fn(...args);
      cache.set(key, result);
      return result;
    };
  }
}
```

### System Health Monitoring

```typescript
// Actual monitoring tools implementation
export class MonitoringTools {
  async getSystemStatus(): Promise<SystemStatus> {
    const status = {
      timestamp: new Date().toISOString(),
      version: "0.4.3",
      status: "operational",
      components: {
        database: await this.getDatabaseStatus(),
        intelligence: await this.getIntelligenceStatus(),
      },
      performance: await this.getPerformanceMetrics(),
    };

    // Assess overall health based on component status
    status.status = this.assessOverallHealth(status);

    return {
      success: true,
      status,
      message: `System is ${status.status}`,
      summary: this.generateStatusSummary(status),
    };
  }

  private assessOverallHealth(status: any): string {
    if (status.components.database?.status === "error") return "critical";
    if (status.intelligence?.status === "error") return "degraded";
    if (status.intelligence?.status === "needs_learning")
      return "ready_for_learning";
    return "operational";
  }
}
```

## Development Architecture

### TypeScript Configuration

```json
// tsconfig.json - Actual build configuration
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Node",
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "declaration": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

### Rust Core Integration

```toml
# rust-core/Cargo.toml - Actual Rust configuration
[package]
name = "in-memoria-core"
version = "0.4.3"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
napi = { version = "3", default-features = false, features = ["napi8", "tokio_rt", "serde-json"] }
napi-derive = "3"
tokio = { version = "1", features = ["full"] }
tree-sitter = "0.22"
tree-sitter-typescript = "0.21"
tree-sitter-javascript = "0.21"
tree-sitter-python = "0.21"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

---

This architecture provides a robust foundation for persistent AI intelligence while maintaining high performance, reliability, and extensibility. The multi-layered approach ensures clean separation of concerns and enables independent scaling of components.
