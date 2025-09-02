# Installation Guide

This guide covers installing In Memoria on Windows, macOS, and Linux systems.

## Prerequisites

### System Requirements

- **Node.js 18+** (20 LTS or 24+ recommended)
- **2GB RAM** minimum (4GB recommended for large codebases)
- **100MB disk space** for installation
- **Additional disk space** for codebase intelligence (varies by project size)

### Supported Platforms

In Memoria uses platform-specific native binaries via optional dependencies:

- **Linux**: x64 GNU libc (`@in-memoria/linux-x64`)
- **macOS**: x64 Intel (`@in-memoria/darwin-x64`) and ARM64 Apple Silicon (`@in-memoria/darwin-arm64`)
- **Windows**: x64 MSVC (`@in-memoria/win32-x64`)

These binaries are automatically installed during `npm install` based on your system.

## Quick Installation

### Global Installation (Recommended)

```bash
# Install globally via npm
npm install -g in-memoria

# The postinstall script automatically rebuilds better-sqlite3
# Platform-specific Rust binaries are installed via optional dependencies

# Verify installation
in-memoria --version
```

**Note:** Installation automatically:

1. Downloads platform-specific native binary (`@in-memoria/[platform]`)
2. Rebuilds `better-sqlite3` for your system via postinstall script  
3. Installs Tree-sitter parsers for JavaScript, TypeScript, Python, and Rust

### Project-Specific Installation

```bash
# Install in project
npm install in-memoria

# Use via npx
npx in-memoria --version
```

### Direct Execution (No Install)

```bash
# Run latest version without installing
npx in-memoria@latest --version

# Learn from current directory
npx in-memoria@latest learn .

# Start MCP server
npx in-memoria@latest server
```

## Platform-Specific Instructions

### Linux Installation

#### Ubuntu/Debian

```bash
# Update package list
sudo apt update

# Install Node.js 20 LTS
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install In Memoria
npm install -g in-memoria

# Verify
in-memoria --version
```

#### RHEL/CentOS/Fedora

```bash
# Install Node.js via NodeSource
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -
sudo dnf install -y nodejs npm

# Install In Memoria
npm install -g in-memoria
```

#### Arch Linux

```bash
# Install Node.js
sudo pacman -S nodejs npm

# Install In Memoria
npm install -g in-memoria
```

### macOS Installation

#### Using Homebrew (Recommended)

```bash
# Install Node.js
brew install node@20

# Install In Memoria
npm install -g in-memoria
```

#### Using Node Version Manager (nvm)

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Restart terminal, then:
nvm install 20
nvm use 20

# Install In Memoria
npm install -g in-memoria
```

#### Direct Download

```bash
# Download and install Node.js from nodejs.org
# Then install In Memoria
npm install -g in-memoria
```

### Windows Installation

#### Using Node.js Installer (Recommended)

1. Download Node.js 20 LTS from [nodejs.org](https://nodejs.org/)
2. Run the installer (includes npm)
3. Open Command Prompt or PowerShell as Administrator
4. Install In Memoria:

```powershell
npm install -g in-memoria
```

#### Using Chocolatey

```powershell
# Install Chocolatey first, then:
choco install nodejs

# Install In Memoria
npm install -g in-memoria
```

#### Using Windows Subsystem for Linux (WSL)

```bash
# In WSL Ubuntu
sudo apt update
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
npm install -g in-memoria
```

## Verification

### Basic Verification

```bash
# Check version
in-memoria --version

# Check help
in-memoria --help

# Test with sample directory
mkdir test-project
cd test-project
echo "function hello() { return 'world'; }" > test.js
in-memoria learn .
```

### Advanced Verification

```bash
# Start MCP server in background
in-memoria server &

# Check server status (in another terminal)
curl -X POST http://localhost:8080 -d '{"method":"ping"}' || echo "Server running"

# Stop background server
pkill -f "in-memoria server"
```

## Post-Installation Setup

### Shell Completion (Optional)

#### Bash

```bash
# Add to ~/.bashrc
eval "$(in-memoria completion bash)"
```

#### Zsh

```bash
# Add to ~/.zshrc
eval "$(in-memoria completion zsh)"
```

#### Fish

```bash
# Add to ~/.config/fish/config.fish
in-memoria completion fish | source
```

### Environment Variables

#### Optional Configuration

```bash
# Set custom database location
export IN_MEMORIA_DB_PATH="$HOME/.in-memoria"

# Set custom log level
export IN_MEMORIA_LOG_LEVEL="info"  # debug, info, warn, error

# Set custom server port
export IN_MEMORIA_PORT="8080"
```

### Directory Structure

After installation, In Memoria creates:

```
~/.in-memoria/                    # Default data directory
├── config.json                  # User configuration
├── intelligence/                 # Learned intelligence databases
│   ├── project-hash.db          # SQLite databases per project
│   └── vectors/                 # SurrealDB vector storage
├── logs/                        # Application logs
│   ├── server.log              # MCP server logs
│   └── analysis.log            # Analysis operation logs
└── cache/                      # Temporary analysis cache
```

## Troubleshooting Installation

### Common Issues

#### Permission Errors (Linux/macOS)

```bash
# Fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Then reinstall
npm install -g in-memoria
```

#### Node.js Version Issues

```bash
# Check current version
node --version

# If too old, update:
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# macOS
brew upgrade node

# Windows: Download from nodejs.org
```

#### Native Module Compilation Issues

**Linux:**

```bash
# Install build tools for better-sqlite3 compilation
sudo apt-get install -y build-essential python3

# Or for RHEL/CentOS
sudo dnf groupinstall "Development Tools"
sudo dnf install python3

# Manual rebuild if postinstall fails
npm rebuild better-sqlite3
```

**macOS:**

```bash
# Install Xcode Command Line Tools
xcode-select --install

# Manual rebuild if needed
npm rebuild better-sqlite3
```

**Windows:**

```powershell
# Install Visual Studio Build Tools for native module compilation
npm install --global windows-build-tools

# Or install Visual Studio Build Tools manually
# Manual rebuild if postinstall fails
npm rebuild better-sqlite3
```

#### Platform Binary Loading Issues

If you see "Unsupported platform" or "Failed to load native binding" errors:

```bash
# Check your platform detection
node -e "console.log(process.platform, process.arch)"

# Verify platform package installation
ls node_modules/@in-memoria/ 2>/dev/null || echo "Platform packages not found"

# Check for version mismatches (In-Memoria v0.4.3)
npm list @in-memoria/linux-x64 @in-memoria/darwin-x64 @in-memoria/darwin-arm64 @in-memoria/win32-x64
```

**Known npm issue with optional dependencies:**

```bash
# Clear everything and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

#### Version Mismatch Errors

If you see "Native binding package version mismatch, expected 0.4.3":

```bash
# This indicates platform package version mismatch
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# You can disable version checks (not recommended):
export NAPI_RS_ENFORCE_VERSION_CHECK=0
```

#### Binary Download Issues

```bash
# Clear npm cache
npm cache clean --force

# Reinstall with verbose output
npm install -g in-memoria --verbose

# Debug native binary loading with environment variables
export NAPI_RS_FORCE_WASI=1          # Force WebAssembly loading (for testing)
export NAPI_RS_ENFORCE_VERSION_CHECK=0  # Disable version checking (not recommended)

# Manual binary verification - supported platforms
node -e "console.log(process.platform, process.arch)"
# Should output one of: linux x64, darwin x64, darwin arm64, win32 x64
```

### Getting Help

#### Check Logs

```bash
# View installation logs
npm install -g in-memoria --verbose

# View runtime logs
in-memoria --debug learn ./test-project
```

#### Validate Installation

```bash
# Full installation test
npx @in-memoria/doctor

# Or manual checks:
node --version          # Should be 18+
npm list -g in-memoria  # Should show version
in-memoria --version    # Should show version
```

#### Report Issues

If installation fails:

1. Check [known issues](https://github.com/pi22by7/In-Memoria/issues)
2. Collect system information:
   ```bash
   node --version
   npm --version
   uname -a  # Linux/macOS
   systeminfo  # Windows
   ```
3. [Open an issue](https://github.com/pi22by7/In-Memoria/issues/new) with:
   - Operating system and version
   - Node.js and npm versions
   - Full error output
   - Installation command used

## Next Steps

After successful installation:

1. **[Getting Started](Getting-Started)** - Learn your first codebase
2. **[MCP Integration](MCP-Integration)** - Connect to AI tools
3. **[Configuration](Configuration)** - Customize behavior
4. **[CLI Reference](CLI-Reference)** - Explore all commands

---

_Installation complete! Ready to give your AI tools persistent memory._
