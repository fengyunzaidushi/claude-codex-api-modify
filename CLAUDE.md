# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`@4xian/ccapi` is a CLI tool for managing Claude Code and Codex configurations, enabling one-click switching between multiple API providers with automatic latency testing and optimal route selection.

**Key Capabilities:**
- Switch between different Claude Code API configurations (URL, auth tokens, models)
- Manage Codex AI provider configurations
- Test network latency and API validity
- Automatically select optimal routes
- Multi-format configuration support (JSON, JSON5, YAML, TOML)
- Bilingual support (Chinese/English)

## Development Commands

### Build and Development
```bash
# Build the project (bundles src/ into dist/index.js using Rollup)
npm run build

# Development mode with watch
npm run dev

# Format code with Prettier
npm run format

# Publish preparation (runs build automatically)
npm run prepublishOnly
```

### Testing the CLI
```bash
# After building, test the CLI locally
node bin/ccapi <command>

# Or install globally for testing
npm install -g .
ccapi <command>
```

## Architecture Overview

### Entry Point and Command Structure

**Main Entry:** `src/index.js`
- Uses `commander` library for CLI interface
- Implements async command initialization with i18n support
- Background version checking on every command execution
- Two command groups: Claude Code commands and Codex commands

**Command Organization:**
```
src/commands/
├── claude/          # Claude Code configuration management
│   ├── auto.js      # Auto-select optimal configuration
│   ├── clear.js     # Clear all configurations
│   ├── env.js       # Environment variable management
│   ├── list.js      # List all configurations
│   ├── ping.js      # Test URL latency
│   ├── set.js       # Set file paths
│   ├── test.js      # Test API validity (with CLI mode)
│   └── use.js       # Switch configurations
├── codex/           # Codex AI provider management
│   ├── auto.js      # Auto-select optimal provider
│   ├── instructions.js
│   ├── list.js      # List Codex providers
│   ├── ping.js      # Test Codex URL latency
│   ├── set.js       # Set Codex config path
│   ├── test.js      # Test Codex API validity
│   └── use.js       # Switch Codex providers
├── lang.js          # Language switching
├── update.js        # Self-update command
└── version.js       # Version display
```

### Utilities Architecture

**Core Utilities:** `src/utils/`
- `config.js` - Read/write `~/.ccapi-config.json` (user settings)
- `config-reader.js` - Parse multi-format files (JSON5, YAML, TOML)
- `codex-config.js` - Parse and update Codex `config.toml`
- `env.js` - System environment variable management (cross-platform)
- `latency-tester.js` - Network latency testing
- `sse-client.js` - SSE client for testing Claude API streaming
- `i18n.js` - Internationalization using message files in `src/i18n/`
- `validator.js` - Configuration validation
- `version-checker.js` - NPM version checking
- `file.js` - File path resolution
- `cleanup.js` - Cleanup helpers

### Configuration Flow

**For Claude Code:**
1. User creates custom API config file (JSON5/YAML/TOML) with providers
2. `ccapi set --api <path>` saves path to `~/.ccapi-config.json`
3. `ccapi use <name>` writes to `~/.claude/settings.json` and system env vars
4. Claude Code reads from `settings.json` or environment variables

**For Codex:**
1. Codex uses `~/.codex/config.toml` with `[model_providers.*]` sections
2. Each provider requires `api_key` and `model` arrays (non-standard fields)
3. `ccapi cx use <name>` updates `auth.json` and system env vars
4. Codex CLI reads configuration from updated files

### Build System

**Rollup Configuration:** `rollup.config.js`
- Input: `src/index.js`
- Output: `dist/index.js` (CommonJS format)
- Shebang: `#!/usr/bin/env node` for CLI execution
- Plugins: node-resolve, commonjs, json, terser (with console preservation)
- External: Node.js builtins (fs, path, os, util)

**Binary:** `bin/ccapi` - Simple shim that requires `dist/index.js`

### Key Design Patterns

**Array Configuration Support:**
- Configurations can use arrays for `url`, `key`, `token`, `model`, `fast`
- Index-based switching (1-indexed for user CLI, 0-indexed internally)
- Auto-alignment in `auto` command: optimal URL index matches token/key index

**Testing Modes:**
- `ping` - Fast network connectivity test (http/https requests)
- `test` - Default: API mock simulation (fast, accurate)
- `test -c` - CLI mode: Spawns real Claude/Codex process (slower, highest accuracy)

**Environment Variables:**
- `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_API_KEY`
- `ANTHROPIC_MODEL`, `ANTHROPIC_SMALL_FAST_MODEL`
- `CCAPI_CURRENT_CONFIG` - Tracks active configuration
- Cross-platform support via `env.js` (Windows registry + Unix exports)

## Important Implementation Details

### Configuration File Formats

**Claude Code API Config (user-defined location):**
```json5
{
  "provider-name": {
    "url": "https://api.example.com" | ["url1", "url2"],
    "key": "api-key" | ["key1", "key2"],
    "token": "auth-token" | ["token1", "token2"],
    "model": "model-name" | ["model1", "model2"],
    "fast": "fast-model" | ["fast1", "fast2"],
    "timeout": 600000,
    "tokens": 65000,
    "http": "http://proxy",
    "https": "https://proxy"
  }
}
```

**Codex Config (`~/.codex/config.toml`):**
```toml
[model_providers.provider-name]
name = "Provider Display Name"
base_url = "https://api.example.com/v1"
env_key = "PROVIDER_ENV_KEY"
wire_api = "responses"
requires_openai_auth = true

# Required for ccapi (non-standard)
api_key = ["key1", "key2"]
model = ["model1", "model2"]
```

### Testing Strategy

**Latency Testing (`ping`):**
- Concurrent HTTP/HTTPS requests to all URLs
- Timeout configurable via `pingTimeout` in config (default 5s)
- Returns millisecond latency

**API Validity Testing (`test`):**
- Default: Simulates Claude API streaming request via `sse-client.js`
- CLI mode (`-c`): Spawns actual Claude/Codex process, monitors for success
- Configurable timeout: `testTimeout` (default 30s standard, 100s CLI)
- CLI concurrency: `testConcurrency` (default 3 for batch testing)

### Cross-Platform Considerations

**Environment Variables:**
- Windows: Uses registry (`HKEY_CURRENT_USER\Environment`)
- Unix: Exports to shell rc files (`.bashrc`, `.zshrc`, `.config/fish/config.fish`)
- Platform detection via `process.platform`

**File Paths:**
- Tilde expansion handled in `utils/file.js`
- Cross-platform path resolution using Node.js `path` module

## Development Workflow

### Adding New Commands

1. Create command file in `src/commands/claude/` or `src/commands/codex/`
2. Export async function that handles command logic
3. Register command in `src/index.js` `initializeProgram()`
4. Add i18n messages in `src/i18n/zh.js` and `src/i18n/en.js`
5. Rebuild with `npm run build`

### Modifying Configuration Logic

**For Claude Code:**
- API config reading: `utils/config-reader.js`
- Settings.json writing: Individual command files (use.js, env.js)
- Environment variable setting: `utils/env.js`

**For Codex:**
- Config parsing: `utils/codex-config.js` (uses `@iarna/toml`)
- Auth.json updating: `commands/codex/use.js`

### Internationalization

- All user-facing strings use `t()` from `utils/i18n.js`
- Message files: `src/i18n/zh.js` (Chinese), `src/i18n/en.js` (English)
- Language stored in `~/.ccapi-config.json` (`language` field)
- Switch via `ccapi lang zh` or `ccapi lang en`

## Common Pitfalls

1. **Forgetting to restart terminal after switching:** Environment variables require terminal restart
2. **Index confusion:** CLI uses 1-indexed, internal code uses 0-indexed
3. **TOML parsing:** Codex config uses strict TOML syntax (no trailing commas like JSON5)
4. **Path resolution:** Always use `expandPath()` from `utils/file.js` for tilde expansion
5. **Array alignment:** When modifying `auto` command logic, ensure URL/key/token indices align correctly

## File Locations

**User Configuration:**
- `~/.ccapi-config.json` - ccapi settings (paths, timeouts, language)
- `~/.claude/settings.json` - Claude Code configuration
- `~/.codex/config.toml` - Codex configuration
- Custom API config file (user-specified location)

**Runtime:**
- `dist/index.js` - Bundled output (generated, do not edit)
- `node_modules/` - Dependencies (gitignored)

## Testing Changes

After modifying code:
```bash
npm run build
node bin/ccapi <command>  # Test locally

# Or for full testing
npm install -g .
ccapi <command>
```

## Version Management

- Version in `package.json` is source of truth
- `ccapi -v` displays version from `package.json`
- Auto-update check on every command (unless disabled)
- Self-update via `ccapi update` (uses npm)
