# Roblox Ultimate Dev Stack — Sample Project

A sample project demonstrating the professional Roblox game development workflow combining **Rojo**, **Studio MCP Server**, **Wally**, and **Claude Code** (AI-assisted coding).

This stack is inspired by how studios like [Frontier](https://www.roblox.com/groups/rivals) (developers of *Roblox Rivals*) build competitive-grade games.

---

## The Stack

| Tool | Role | Why |
|---|---|---|
| [Rojo](https://rojo.space) | Code sync (VS Code ↔ Studio) | Write Luau in VS Code with Git, Claude, and Cursor |
| [Studio MCP Server](https://github.com/Roblox/studio-mcp) | AI ↔ Studio bridge | Let Claude directly generate assets, textures, and models in Studio |
| [Wally](https://wally.run) | Package manager | Install community libraries like `npm` for Roblox |
| [Claude Code](https://claude.ai/claude-code) | AI coding assistant | Generate, refactor, and debug Luau code with full project context |

---

## Architecture Overview

```
                  ┌─────────────────┐
                  │   Claude Code   │
                  └────────┬────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
     ┌────────▼────────┐     ┌─────────▼────────┐
     │   Rojo + VS Code│     │ Studio MCP Server │
     │  (write scripts)│     │ (generate assets) │
     └────────┬────────┘     └─────────┬────────┘
              │                         │
              └────────────┬────────────┘
                           │  HTTP sync
                  ┌────────▼────────┐
                  │  Roblox Studio  │
                  └─────────────────┘
```

- **Rojo** handles all `.luau` scripts — synced from your local `src/` folder to Studio in real time
- **Studio MCP** gives Claude "hands" to directly operate Studio: generate textures, place models, adjust lighting
- **Wally** manages third-party Luau packages declared in `wally.toml`
- **Claude Code** has full context of your codebase and can instruct both Rojo files and Studio MCP simultaneously

---

## Project Structure

```
roblox-ultimate-stack/
├── src/
│   ├── client/           # LocalScripts — run on the player's machine
│   │   └── MovementController.luau
│   ├── server/           # Scripts — server-only (anti-cheat logic)
│   │   └── WeaponSystem.luau
│   └── shared/           # ModuleScripts — shared between server & client
│       └── GunModule.luau
├── packages/             # Wally-managed dependencies (auto-generated)
├── default.project.json  # Rojo project mapping
├── wally.toml            # Package dependencies
└── README.md
```

---

## Prerequisites

- [Roblox Studio](https://www.roblox.com/create)
- [VS Code](https://code.visualstudio.com/)
- [Rojo CLI](https://rojo.space/docs/v7/getting-started/installation/) (`aftman install` or direct binary)
- [Wally CLI](https://wally.run/)
- [Claude Code](https://claude.ai/claude-code)
- Rojo VS Code Extension — search `"Rojo"` in VS Code Extensions
- Rojo Studio Plugin — search `"Rojo"` in Roblox Creator Store

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/roblox-ultimate-stack.git
cd roblox-ultimate-stack
```

### 2. Install Wally packages

```bash
wally install
```

### 3. Start Rojo sync server

```bash
rojo serve
```

### 4. Connect Studio

- Open Roblox Studio with a blank place
- Open the **Rojo plugin** panel
- Click **Connect** (default address: `localhost:34872`)
- You should see `"Connected"` — your `src/` files now live in Studio

### 5. Configure Studio MCP (optional, for AI asset generation)

Follow the [Studio MCP Server setup guide](https://github.com/Roblox/studio-mcp) to enable Claude to directly operate Studio.

Once configured, you can instruct Claude Code:
> "Generate a post-apocalyptic wall texture at 1024 resolution using Studio's Texture Generator and place it on the Part named 'Arena_Wall_01'."

---

## Development Workflow

### Writing Scripts (Rojo path)

1. Open the project in VS Code
2. Edit or create `.luau` files under `src/`
3. Rojo syncs changes to Studio within ~0.1 seconds
4. Press **Play** in Studio to test

### Generating Assets (MCP path)

With Claude Code connected to Studio MCP:
- Generate textures: `"Apply a grunge metal texture to all Parts tagged 'Wall' in Workspace"`
- Place models: `"Insert a SpawnPad model at position (0, 0, 0) and name it 'SpawnPoint_Blue'"`
- Adjust lighting: `"Set Lighting.Ambient to a cool blue tone to match a night arena"`

### Using Claude Code for Luau

When asking Claude to write code for this project, use the following context prompt:

> "I am developing a Roblox game using Rojo. Use Luau. Follow these conventions:
> - Use `task.spawn` / `task.delay` instead of `coroutine.wrap`
> - Use `workspace:Raycast()` for all ray detection
> - Modular structure with ModuleScripts in `src/shared/`
> - File names follow Rojo convention: `ModuleName.luau`, `Script.server.luau`, `LocalScript.client.luau`"

---

## Rojo Project Mapping (`default.project.json`)

```json
{
  "name": "RobloxUltimateStack",
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": {
      "Shared": { "$path": "src/shared" }
    },
    "ServerScriptService": {
      "Server": { "$path": "src/server" }
    },
    "StarterPlayer": {
      "StarterPlayerScripts": {
        "Client": { "$path": "src/client" }
      }
    }
  }
}
```

---

## Key Concepts

### Why Rojo over Studio's built-in editor?

Studio's script editor lacks Git integration, modern AI tooling, and multi-file refactoring. Rojo turns your game into a standard software project — enabling the full VS Code ecosystem.

### Why MCP over manual asset creation?

Studio MCP gives Claude direct programmatic access to Studio's generators (Texture, Material, Terrain). Instead of manually clicking through menus, you describe what you want and Claude executes it precisely.

### Why Wally?

Wally is Roblox's equivalent of `npm`. Instead of copy-pasting community scripts, declare dependencies in `wally.toml` and install them reproducibly:

```toml
[dependencies]
Knit = "evaera/knit@1.5.1"
Promise = "evaera/promise@4.0.0"
```

---

## Further Reading

- [Rojo Documentation](https://rojo.space/docs/v7/)
- [Roblox Studio MCP Server](https://github.com/Roblox/studio-mcp)
- [Wally Package Registry](https://wally.run)
- [Luau Language Reference](https://luau.org)
- [Roblox Creator Documentation](https://create.roblox.com/docs)
- [FE Gun Kit](https://www.roblox.com/library/11827049229/) — reference implementation for FPS shooting mechanics
- [Dev conversation notes](./roblox-rivals-dev-conversation.md) — background research on building a Rivals-style game
