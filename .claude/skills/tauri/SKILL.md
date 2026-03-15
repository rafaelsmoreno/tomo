---
name: tauri
description: Tauri v2 desktop app reference — Rust commands, permission model, IPC, window management, and bundling. Use when working on Tauri desktop features.
---

# Tauri v2 Reference

## Project Structure

```
src-tauri/
  Cargo.toml              # Rust dependencies
  tauri.conf.json          # App config (window, bundle, security)
  capabilities/            # Permission definitions
    default.json           # Default capability set
  src/
    main.rs                # Entry point
    lib.rs                 # Commands and setup
  icons/                   # App icons (all sizes)
src/                       # Frontend (Vite + React)
```

## Commands (Frontend → Backend)

### Rust side
```rust
#[tauri::command]
async fn read_file(path: String) -> Result<String, String> {
    std::fs::read_to_string(&path).map_err(|e| e.to_string())
}

// Register in builder
fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![read_file])
        .run(tauri::generate_context!())
        .expect("error running app");
}
```

### Frontend side
```typescript
import { invoke } from '@tauri-apps/api/core';

const content = await invoke<string>('read_file', { path: '/some/file.txt' });
```

### State Management
```rust
struct AppState { db: Mutex<Database> }

#[tauri::command]
async fn query(state: tauri::State<'_, AppState>) -> Result<Vec<Row>, String> {
    let db = state.db.lock().unwrap();
    // ...
}

// Register state
tauri::Builder::default()
    .manage(AppState { db: Mutex::new(db) })
```

## Permission Model (v2)

### Capabilities (capabilities/default.json)
```json
{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:allow-read-text-file",
    "fs:allow-write-text-file",
    "dialog:allow-open"
  ]
}
```

### Key Principles
- **Default deny:** no API access without explicit permission
- **Per-window:** each window can have different capabilities
- **Scoped fs:** restrict file access to specific directories
- Permissions reference: `<plugin>:allow-<command>` or `<plugin>:deny-<command>`

### File System Scopes
```json
{
  "identifier": "fs:allow-read-text-file",
  "allow": [{ "path": "$APPDATA/**" }, { "path": "$HOME/Books/**" }]
}
```

## Events (Bidirectional)

```rust
// Rust → Frontend
app.emit("download-progress", payload)?;

// Frontend → Rust
listen("download-progress", (event) => { console.log(event.payload); });

// Frontend emit
emit("user-action", { action: "bookmark" });
```

## File System

- `@tauri-apps/plugin-fs`: read, write, exists, mkdir, readDir, remove
- Path helpers: `appDataDir()`, `homeDir()`, `resourceDir()`, `desktopDir()`
- BaseDirectory enum for scoped access
- Always use Tauri's fs plugin, not Node.js fs (security boundary)

## Window Management

```json
// tauri.conf.json
{
  "app": {
    "windows": [{
      "title": "Tomo",
      "width": 1024,
      "height": 768,
      "resizable": true,
      "decorations": true
    }]
  }
}
```

Multi-window: create from Rust with `tauri::WebviewWindowBuilder`.

## Bundling

- `cargo tauri build` — produces platform-specific installers
- Outputs: `.dmg`/`.app` (macOS), `.msi`/`.exe` (Windows), `.AppImage`/`.deb` (Linux)
- Auto-updater: `tauri-plugin-updater` with endpoint configuration
- Code signing: configured in `tauri.conf.json` bundle section

## Development Workflow

- `cargo tauri dev` — starts Vite dev server + Rust backend with hot reload
- Frontend changes: instant (Vite HMR)
- Rust changes: triggers recompile (~2-5s incremental)
- `cargo tauri build` — production build (optimized, stripped)

### Vite Integration
```json
// tauri.conf.json
{
  "build": {
    "devUrl": "http://localhost:5173",
    "frontendDist": "../dist"
  }
}
```

## Common Pitfalls

- **Permissions not granted:** commands silently fail — check capabilities config
- **Serde mismatches:** Rust struct fields must match invoke argument names (camelCase from JS → snake_case in Rust handled by tauri)
- **Async commands:** must return `Result<T, String>` (or custom error type implementing Serialize)
- **Path handling:** use Tauri path APIs, not hardcoded paths — they differ by OS
- **Large payloads:** IPC serializes to JSON — avoid sending large binary data through invoke (use fs plugin instead)
