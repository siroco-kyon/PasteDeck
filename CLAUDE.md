# CLAUDE.md
必ず日本語で回答してください。

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Agreement

- Run the tests for what you changed once, and the full suite once at the end. Do not benchmark, compare old and new behavior, or re-run passing tests unless asked.
- For a bug that is hard to reproduce, or a risky change such as a migration, check as much as you need to.
- Do what was asked. If you notice other work worth doing, list it at the end and leave it alone.
- Do not take reports from subagents or other agents on trust. Verify them and make your own judgement.

## Development Commands

```bash
# Start full development environment (Vite dev server + Electron)
npm run dev

# Individual process debugging
npm run dev:vite              # React dev server only (port 3000)
npm run dev:electron          # Compile main+preload, then start Electron

# TypeScript type checking
npx tsc -p tsconfig.main.json     # Compile main process
npx tsc --noEmit                   # Type check renderer (no output)

# Production builds
npm run build                 # Full build (renderer + main + preload)
npm run build:main            # Compile main process only → dist/main/
npm run build:preload         # Compile preload script → dist/preload/
npm run build:renderer        # Build React app → dist/renderer/

# Distribution packages
npm run build:win             # Windows NSIS installer → release/
npm run build:mac             # macOS DMG → release/
npm run build:linux           # Linux AppImage → release/

# Quality checks
npm run lint                  # ESLint (max-warnings 0)
npm test                      # Vitest (no test files exist yet)

# Startup smoke test (auto-exits after 3 seconds)
npm run test:startup
```

### Troubleshooting Native Modules (Windows/WSL)
```bash
# better-sqlite3 compatibility issues
npx electron-rebuild

# Full dependency reset
rm -rf node_modules package-lock.json && npm install
```

## Architecture Overview

### Electron Multi-Process Architecture
This app uses Electron's secure architecture with **context isolation enabled**:

- **Main Process** (`src/main/`): Node.js — app lifecycle, database, IPC handlers, tray, shortcuts
- **Preload Script** (`src/preload/preload.ts`): Bundled separately by esbuild (`scripts/build-preload.js`). Bridges main ↔ renderer via `contextBridge`, exposing `window.electronAPI.*`
- **Renderer Process** (`src/renderer/`): React app with no Node.js access

Main and renderer have separate TypeScript configurations. `npm run build:preload` bundles the preload and everything it imports into one IIFE file, because the Electron sandbox restricts relative `require` and has no `module`/`exports`. esbuild does not type-check; `tsconfig.preload.json` covers the preload sources (`npx tsc --noEmit -p tsconfig.preload.json`).

### Dual TypeScript Compilation
1. **`tsconfig.main.json`**: CommonJS, Node.js environment → `dist/main/`
   - Includes `src/main/**/*` and `src/shared/**/*`

2. **`tsconfig.json`**: ESModules, Vite/browser environment → `dist/renderer/`
   - Excludes main process files
   - Path aliases: `@/*`, `@/shared/*`, `@/renderer/*`

`src/shared/types.ts` is the single source of truth for types shared across both contexts.

### Storage Architecture (SQLite with JSON Fallback)
The app uses **Better SQLite3** as primary storage, with automatic fallback to a JSON file if SQLite fails (common on WSL/Windows due to native binary issues):

- **SQLite primary**: `src/main/db/schema.ts` (init) + `src/main/db/operations.ts` (CRUD)
- **JSON fallback**: `src/main/db/jsonStorage.ts` — async file-based storage at `userData/clipboard-manager-data.json`
- **Fallback trigger**: `src/main/main.ts` `initializeApp()` catches SQLite init errors and calls `initializeJsonStorage()`
- **Handler fallback**: IPC handlers in `src/main/ipc/handlers.ts` also have per-call try/catch that falls back to `JsonOperations`

SQLite schema tables: `categories`, `snippets`, `settings`. Tags stored as JSON strings. Auto-timestamps via triggers, foreign keys enabled.

### IPC Communication Pattern
All channels are typed constants in `src/shared/types.ts` → `IPC_CHANNELS`. All responses use `IPCResponse<T> = SuccessResponse<T> | ErrorResponse`.

Data flow: `React Components` → `Custom Hooks` → `window.electronAPI.*` → `Preload` → `ipcRenderer.invoke` → `ipcMain.handle` → `DB Operations`

### State Management (Renderer)
Custom hooks in `src/renderer/hooks/`:
- `useCategories()` — Category CRUD with optimistic updates
- `useSnippets(filters)` — Snippet management with real-time search
- `useTheme()` — Dark/light mode following system preference
- `useElectronEvents()` — Global shortcut and system event handling

## Japanese Documentation Requirements
All code must include Japanese comments explaining:
- **何をする部分か** (What this part does)
- **なぜ必要か** (Why this is needed)

## Important Technical Details

### Placeholder Replacement
Executed at copy-to-clipboard time (not at storage time) by `replacePlaceholders()`, which exists twice: `src/main/ipc/handlers.ts` and `src/main/tray/trayManager.ts`. Change both together. Supported: `{date}`, `{time}`, `{datetime}`, `{username}`, `{clipboard}`.

### Security Constraints
- `nodeIntegration: false`, `contextIsolation: true`, `webSecurity: true`
- IPC input validation on all channels
- Never bypass these settings or enable `nodeIntegration`

### Development Workflow Notes
- **Main process changes require Electron restart** — no hot-reload for main/preload
- **Renderer changes auto-reload** via Vite HMR
- **Reset database**: delete `%APPDATA%/clipboard-manager/` (Windows) or `~/.config/clipboard-manager/` (Linux)
- **Logs**: `%APPDATA%/clipboard-manager/logs/` (Windows) or `~/.config/clipboard-manager/logs/` (Linux)
