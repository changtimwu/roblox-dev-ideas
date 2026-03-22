# Roblox PvP Shooter Game Development — Google AI Mode Conversation

> Source: Google AI Mode conversation (shared link)
> Date: ~2026-03-23

---

## Q1: How to implement a PvP shooter game like Roblox Rivals?

To build a fast-paced competitive PvP shooter like Roblox Rivals, focus on four core systems:

### 1. Core Shooting System
- Use **Raycast** to detect bullet trajectory (faster and more suitable for competitive games than physical projectiles)
- Create a **first-person viewmodel** (arms + weapon model visible only to the local player), implement bobbing and sway for realism
- **Server-side validation** of all shot requests to prevent cheating; apply damage to `Humanoid.HP` based on hit part (e.g. headshot multiplier)

### 2. Movement System
Rivals is known for its "Movement Techs":
- **Slide**: When the player presses crouch while sprinting, increase speed and lower the collision box height
- **Momentum Jump**: Implement inertia inheritance — jumping at the end of a slide gives extra horizontal impulse
- **Explosion Jump**: Apply upward `VectorForce` to the player via an explosion (e.g. grenade), an advanced in-game technique

### 3. Round & Matchmaking Logic
- Place detection zones in the lobby; teleport two players to an isolated arena when both enter
- Use `TeleportService` or matchmaking libraries for global 1v1 to 5v5 battles

### 4. Loadout & Progression System
- Implement a custom loadout slot: Primary, Secondary, Melee, Utility
- Keys earned from missions can unlock new weapons or cosmetics
- Track wins, win streaks, and level — store data in `DataStoreService`

---

## Q2: Please introduce FE Gun Kit and Arsenal Framework. I thought just Roblox Studio is enough.

Roblox Studio alone **is** sufficient (Lua scripting, physics engine, and model tools are all built in). However, building a shooter from scratch is extremely time-consuming — bullets, animations, sounds, reloading, recoil, damage detection, UI, etc. That's why many developers use a **Kit** or **Framework** as a foundation to save hundreds of hours.

### FE Gun Kit (Most Popular Open-Source Option)
- The most widely-used, longest-standing open-source shooting script system on Roblox
- **FE** = Filtering Enabled — Roblox's security mechanism to prevent cheating. This kit ensures weapons sync correctly and securely between server and client

### Arsenal Framework (Arsenal-style)
- *Arsenal* is one of the most successful shooters on Roblox. While its source code isn't fully public, the community has many open-source frameworks mimicking its systems

### Why not start from scratch?
- Even the *Rivals* dev team references these frameworks
- These kits already handle **lag compensation** and validation (the hardest part of shooters)
- They include working viewmodel animation synced to the camera

---

## Q3: What programming language are these frameworks based on?

All frameworks are written in **Luau**.

### What is Luau?
Luau is a language developed by Roblox based on **Lua 5.1**, with significant performance optimizations and additional features for large-scale game development.

### Core Features of Luau
- **Optional Type Annotations**: Define variable types like TypeScript or C# (e.g. `local damage: number`), reducing bugs in complex weapon frameworks
- **High Performance**: Much faster than native Lua 5.1, especially for raycast and vector math operations
- **Async Support**: Uses the `task` library (e.g. `task.spawn`, `task.delay`) for smooth concurrent handling of bullet flight, animations, and server validation

### Structure you'll see in FE Gun Kit / Arsenal Framework
- **ModuleScript**: Core logic (recoil calculation, ballistic physics) written in ModuleScripts for sharing between server and client
- **RemoteEvent**: When the mouse is clicked in a LocalScript, this event fires to notify the server: "I fired — please calculate damage!"

---

## Q4: You mentioned "Luau is much faster than native Lua 5.1" — does that imply it's a compiled language?

**Luau is still interpreted**, but uses JIT-like techniques and deep optimizations that bring its execution speed close to compiled languages.

### Why is Luau fast?
- **Bytecode Compilation**: When you press "Play", Roblox compiles your Luau code into highly optimized bytecode — more compact than native Lua 5.1
- **JIT-like Optimization**: Frequently-used code paths are converted directly into machine code at runtime, bypassing the interpreter
- **Type-Guided Optimization**: If you annotate types (e.g. `local x: number`), the engine skips costly dynamic type checks

### FE Gun Kit Code Example (Simplified)

```lua
-- Typically placed in a ModuleScript
local GunModule = {}

-- Define fire function (Server-side Validation)
function GunModule.Fire(player, tool, startPos, mousePos)
    -- 1. Calculate direction
    local direction = (mousePos - startPos).Unit * 500  -- range: 500 studs

    -- 2. Set raycast params (exclude the shooter)
    local raycastParams = RaycastParams.new()
    raycastParams.FilterDescendantsInstances = {player.Character}

    -- 3. Execute raycast (Luau's fastest computation)
    local raycastResult = workspace:Raycast(startPos, direction, raycastParams)

    if raycastResult then
        local hitInstance = raycastResult.Instance
        local model = hitInstance:FindFirstAncestorOfClass("Model")

        -- 4. Check if a Humanoid was hit
        if model and model:FindFirstChild("Humanoid") then
            local humanoid = model.Humanoid
            -- Check for headshot (high damage in Rivals)
            local damage = (hitInstance.Name == "Head") and 100 or 25
            humanoid:TakeDamage(damage)
            print(player.Name .. " hit " .. model.Name .. " for " .. damage .. " damage")
        end
    end
end

return GunModule
```

---

## Q5: Lua's JIT generates code even faster than some compiled languages

Agreed! LuaJIT is famous for being "impossibly fast" — in some benchmarks it rivals C++. Roblox's Luau absorbed many of those optimization techniques (though not a full LuaJIT port, for server security reasons).

### Hit Feedback Implementation (Hitmarker + Headshot Sound)

In Rivals, hitting an enemy shows an "X" on screen with a crisp "ding" sound.

**Server Script** (in `ServerScriptService`):
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HitEvent = ReplicatedStorage:WaitForChild("HitFeedbackEvent")  -- create RemoteEvent first

function OnHit(player, targetPart)
    local character = targetPart.Parent
    local humanoid = character:FindFirstChild("Humanoid")

    if humanoid and humanoid.Health > 0 then
        local isHeadshot = (targetPart.Name == "Head")
        local damage = isHeadshot and 100 or 25
        humanoid:TakeDamage(damage)
        -- Send feedback signal to the shooting player
        HitEvent:FireClient(player, isHeadshot)
    end
end
```

**Client LocalScript** (in `StarterPlayerScripts`):
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HitEvent = ReplicatedStorage:WaitForChild("HitFeedbackEvent")
local SoundService = game:GetService("SoundService")

local HitSound = Instance.new("Sound")
HitSound.SoundId = "rbxassetid://160432334"        -- normal hit sound

local HeadshotSound = Instance.new("Sound")
HeadshotSound.SoundId = "rbxassetid://5210289143"  -- headshot crisp sound

HitEvent.OnClientEvent:Connect(function(isHeadshot)
    if isHeadshot then
        HeadshotSound:Play()
        -- Add screen flash / red vignette logic here
    else
        HitSound:Play()
    end
    print(isHeadshot and "Headshot!" or "Hit!")
    -- Trigger "X" hitmarker UI to show for 0.1 seconds here
end)
```

---

## Q6: Can Roblox Studio work with an AI-assisted coding tool like Claude Code?

**Yes**, but since Roblox Studio is a closed IDE, you need a bridging approach.

### Option 1: Official MCP Server (Best Choice)
Roblox officially supports a **Model Context Protocol (MCP)** server, letting Claude Desktop or Claude Code directly "see" and "operate" your Roblox Studio content.
- Claude can create Parts, generate and insert Scripts, and even execute Luau code directly in Studio

### Option 2: Rojo + VS Code (Professional Standard)
Use VS Code with Claude Dev, Cursor, or similar AI tools — the most stable workflow for large-scale development.

### Option 3: Studio Built-in AI Assistant
Roblox Studio has a built-in [Assistant](https://create.roblox.com/docs/assistant/guide) — no installation needed, directly in the right sidebar. Can generate code and explain script errors, but less powerful than Claude 3.5/4.0 for complex logic.

### Option 4: Third-party AI Plugins
Community-built plugins integrate Claude's API directly inside Studio.

---

## Q7: Roblox's built-in Assistant sucks. Tell me more about Rojo.

Rojo is the **professional standard** used by studios like *Frontier* (the developers of Rivals).

### Why Rojo is a "Dream Tool"
Rojo is a sync tool that lets you write code in **VS Code** and have it reflected instantly in **Roblox Studio**.

Benefits:
- **Use powerful AI tools** in VS Code: Claude, Cursor, GitHub Copilot — their Luau understanding is far superior to Studio's built-in Assistant
- **File-based project management**: Manage `.luau` files in folders like a web project, instead of clicking around Studio's Explorer
- **Version control**: Use Git — `git revert` to roll back bad changes, which is very hard to do in Studio alone

### Quick Setup

**Step 1: Install tools**
- Install the **Rojo VS Code Extension** from the Extensions marketplace
- Install the **Rojo Plugin** in Studio from Creator Store
- Install the Rojo CLI via `aftman` or download the binary directly

**Step 2: Initialize project**
```bash
rojo init my-rivals-game
cd my-rivals-game
rojo serve
```

**Step 3: Connect Studio**
- Open a blank place in Roblox Studio
- Open the Rojo plugin panel and click **Connect**
- `.luau` files created in your VS Code folder automatically appear in Studio's Explorer

### Prompt for Claude (Roblox Professional Mode)
When using Claude with a Rojo project, start with this system prompt:
> "I am developing a Roblox game using Rojo. Please write code in Luau language.
> - Use `task.spawn` instead of `coroutine.wrap`
> - Prefer `workspace:Raycast()` for ray detection
> - Modular development using ModuleScripts
> - Name script files following Rojo conventions (e.g. `WeaponSystem.luau`)"

---

## Q8: How does Rojo communicate with Roblox Studio? Does it depend on the Roblox MCP server?

**No — Rojo does NOT depend on Roblox's official MCP server.** It's a mature, independently-developed communication architecture.

### Communication Mechanism: HTTP Polling
- **Rojo CLI** (`rojo serve`): Starts a small HTTP server on your local machine (usually `localhost:34872`), monitoring file changes on disk
- **Studio Plugin**: Continuously polls the local Rojo server: "Any file updates?" and applies changes directly to the game engine

### Sync Flow
1. You save a `.luau` file in VS Code
2. Rojo server instantly converts it to Roblox "Instance Data"
3. The Studio plugin receives the update and modifies the `Script` object in the engine

### Rojo vs MCP — Key Difference
| | Rojo | MCP Server |
|---|---|---|
| **Purpose** | File/code sync (disk → Studio) | Gives Claude "hands" to operate Studio UI |
| **Controls** | `.luau` files, project structure | Texture Generator, Material Generator, Terrain Editor, model placement |
| **Use case** | Writing scripts, version control | Asset generation, scene composition |

> **Note**: Rojo is primarily **one-way sync** (disk → Studio). If you edit code directly in Studio, it won't sync back to disk unless you run `rojo extract` or configure bidirectional sync.

---

## Q9: The MCP server can do things Rojo can't — like instructing Roblox Studio's geometry/texture generation

**Correct!** They serve completely different development dimensions.

### What MCP Can Do That Rojo Cannot
- **AI-Driven Asset Generation**: `"Claude, generate a post-apocalyptic wall texture at 1024 resolution using the Texture Generator"`
- **Scene Composition**: Place, rotate, and scale 3D models by name or tag
- **Lighting Adjustment**: Modify `Lighting` service properties (atmosphere, color correction)
- **Direct Luau Execution**: Run arbitrary Luau code inside Studio without file sync

### The Ultimate Development Stack

Use **both together**:

| Role | Tool | Purpose |
|---|---|---|
| "Left Hand" | **Studio MCP** | Visual & asset generation |
| "Right Hand" | **Rojo + VS Code** | Logic & scripting |

**Workflow example for implementing a "Slide" mechanic:**
1. **MCP**: `"Claude, create a Part named 'SlideEffect_Particles', place it in Workspace.Effects"`
2. **Rojo**: Write `src/client/MovementController.luau` in VS Code referencing that Part by name
3. Rojo syncs the script to Studio in ~0.1 seconds — press Run to test immediately

---

## Q10: Is there a GitHub repo demonstrating this ultimate game dev workflow?

No single repo currently combines **Rojo + Studio MCP + Rivals template** (MCP is very new — released by Anthropic in late 2024).

### Building the Ultimate Environment — Key Repos

**1. Studio MCP Server** (core communication bridge)
- Provides the MCP interface for Claude to execute `GetChildren`, `InsertModel`, `RunScript`

**2. Rojo** (project sync — professional standard)
- [rojo.space](https://rojo.space) — industry standard for code & version control
- Its project structure is the best template for Luau development

**3. Wally** (Roblox's package manager — like `npm`)
- Lets Claude download mature `Network` or `UI` libraries from Wally instead of writing from scratch

### Recommended Project Structure

```
my-rivals-game/
├── .github/          # CI/CD automation
├── src/
│   ├── client/       # LocalScripts (run on player's machine)
│   ├── server/       # Scripts (server-only, anti-cheat)
│   └── shared/       # ModuleScripts (shared between server & client)
├── default.project.json   # Rojo mapping config
└── wally.toml             # Package dependencies
```

### Reference for Shooting Game Logic
- **FPS-Framework** on GitHub: Clear Rojo file structure, good reference for slide & shooting logic for Claude to analyze

---

## Key Takeaways

| Topic | Recommendation |
|---|---|
| Language | **Luau** (Roblox's Lua 5.1 superset) |
| Shooting | **Raycast** (not physical bullets) |
| Starting point | **FE Gun Kit** (download, modify params, test) |
| Code editor | **VS Code** + Rojo extension |
| AI assistant | **Claude** (via Rojo project context) |
| Asset generation | **Claude + Studio MCP Server** |
| Advanced workflow | **Rojo + MCP + Wally** (ultimate stack) |
| Version control | **Git** (enabled by Rojo's file-based structure) |
