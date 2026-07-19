# Flappy Bird — .NET 10 + SDL2

A small, self-contained **Flappy Bird** clone written in modern C# on **.NET 10**, rendering directly through **SDL2** via the [Silk.NET](https://github.com/dotnet/Silk.NET) bindings. There are no game-engine dependencies and no external art assets — every sprite, the ground, the clouds, the pipes and even the on-screen text are drawn at runtime with plain filled rectangles.

> The solution/project is historically named `TheAdventure`, but the produced executable is **`FlappyBird`** (see `AssemblyName` in the `.csproj`).

---

## Table of contents

- [Gameplay](#gameplay)
- [Controls](#controls)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Configuration & tuning](#configuration--tuning)
- [High-score persistence](#high-score-persistence)
- [Cross-platform / native SDL2 loading](#cross-platform--native-sdl2-loading)
- [Troubleshooting](#troubleshooting)

---

## Gameplay

Classic Flappy Bird rules:

- The bird constantly falls due to gravity; each *flap* gives it an upward impulse.
- Pipes scroll in from the right with a randomized vertical gap.
- You score **+1** for every pipe you pass.
- Touching a pipe, the ground, or the ceiling ends the run.
- Your **best score**, **total runs**, and **last played** date are saved between sessions.

The game runs as a simple finite-state machine with three states:

| State | Description |
|-------|-------------|
| `Ready` | Title screen; the bird idly bobs up and down waiting for the first flap. |
| `Playing` | Physics, pipe spawning, scoring and collision detection are active. |
| `GameOver` | The bird drops to the ground and a summary panel shows the score, best and run count. |

## Controls

| Action | Keys / Input |
|--------|--------------|
| Flap | `Space`, `Up Arrow`, `W`, left mouse click, or touch tap |
| Restart (after game over) | `Space` or `R` |
| Quit | `Esc` or closing the window |

> After a game over there is a short (~0.6s) delay before a restart is accepted, so you don't instantly re-launch by holding flap.

## Requirements

- **[.NET 10 SDK](https://dotnet.microsoft.com/download)** (the project targets `net10.0`).
- **SDL2 native library** available on your platform:
  - **Windows:** `SDL2.dll`
  - **Linux:** `libSDL2-2.0.so`
  - **macOS:** `libSDL2-2.0.dylib`

The code expects the native SDL2 library under a `runtimes/<rid>/native/` folder next to the executable (e.g. `runtimes/win-x64/native/SDL2.dll`). The `Silk.NET.SDL` NuGet package normally provides these natives on restore/publish. See [Cross-platform / native SDL2 loading](#cross-platform--native-sdl2-loading) if the library is not found.

## Getting started

Clone the repo and, from the project root:

```bash
# Restore NuGet dependencies
dotnet restore

# Build
dotnet build -c Release

# Run
dotnet run -c Release
```

To produce a self-contained, distributable build:

```bash
# Example for 64-bit Windows; swap the RID for linux-x64 / osx-x64 / osx-arm64 as needed
dotnet publish -c Release -r win-x64 --self-contained
```

### NuGet dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `Silk.NET.SDL` | 2.23.0 | SDL2 P/Invoke bindings (window, renderer, events) |
| `Silk.NET.Input.Sdl` | 2.23.0 | SDL input backend |
| `Silk.NET.Windowing.Sdl` | 2.23.0 | SDL windowing backend |

The project is compiled with `Nullable`, `ImplicitUsings`, `AllowUnsafeBlocks` and **`TreatWarningsAsErrors`** enabled, so the build stays warning-clean.

## How it works

### Main loop

`Program.Main` creates a `GameApp` and runs it inside a try/catch that maps `SdlException` and generic failures to distinct process exit codes (`1` and `2`). `GameApp.Run` drives a fixed-order **poll input → update → render** loop:

1. **Timing** — a `Stopwatch` produces a delta time, clamped to a `1/30s` maximum so a stall never produces a huge physics step (prevents tunneling through pipes).
2. **Input** — SDL events are drained each frame into an immutable `InputSnapshot` (`flap`, `restart`, `quit`).
3. **Update** — physics and game logic advance based on the current `GameState`.
4. **Render** — the scene is redrawn every frame (sky clear → clouds → pipes → ground → bird → UI).

### Entities

All game objects derive from the abstract `GameEntity` (which implements `IGameEntity`) and expose `Update`/`Render` that short-circuit when the entity is not alive. A generic `EntityManager<T>` owns collections of entities, updates them, renders them, and automatically prunes dead ones each frame.

- **`Bird`** — applies gravity, capped fall speed and a flap impulse; computes a rotation and a wing-flap animation phase; exposes an axis-aligned bounding box for collisions.
- **`Pipe`** — scrolls left, exposes separate top/bottom bounding boxes and a `Scored` flag, and kills itself when it leaves the screen.
- **`Cloud`** — pure decoration; drifts left and wraps around to the right edge.
- **`Ground`** — a scrolling ground strip with a repeating texture pattern.

Collision uses simple **AABB** intersection (`AabbBox.Intersects`).

### Rendering

There is **no texture/image loading**. The `Renderer` wraps the raw SDL window + renderer and offers just `FillRect` and `DrawRectOutline` (plus frame begin/end). Everything visual is composed from rectangles:

- `RgbColor` is a small immutable color struct with a named palette (sky, pipe, bird, ground, etc.).
- `BitmapFont` is a hand-rolled 5×7 pixel font. Each glyph is encoded as seven 5-bit rows and drawn as scaled square "pixels", with optional drop shadow and centered layout — this is how the score and menu text appear.

### Persistence

`ScoreStore` asynchronously loads/saves `HighScoreData` as JSON using `System.Text.Json` **source generation** (`HighScoreJsonContext`), which keeps it trim/AOT-friendly and fast. Saving happens in the background when a run ends; any pending save is awaited on shutdown. All I/O failures are caught and logged rather than crashing the game.

## Project structure

```
.
├── Program.cs                    # Entry point + top-level error handling
├── SdlContext.cs                 # Locates & loads the native SDL2 library per-OS/arch
├── KeyCodes.cs                   # SDL scancode -> KeyCode enum
├── MouseButton.cs                # Mouse button enum
├── TheAdventure.csproj           # net10.0 project; AssemblyName = FlappyBird
├── TheAdventure.sln
└── Game/
    ├── GameApp.cs                # Main loop, state machine, input handling, scoring
    ├── GameConfig.cs             # All tunable constants (physics, sizes, spawn rates)
    ├── GameState.cs              # Ready / Playing / GameOver enum
    ├── Entities/
    │   ├── IGameEntity.cs        # Entity contract
    │   ├── GameEntity.cs         # Abstract base (position, alive flag, update/render)
    │   ├── EntityManager.cs      # Generic collection: update, render, prune dead
    │   ├── AabbBox.cs            # Axis-aligned bounding box + intersection test
    │   ├── Bird.cs               # Player: gravity, flap, rotation, drawing
    │   ├── Pipe.cs               # Scrolling obstacle with a gap
    │   ├── Cloud.cs              # Decorative parallax cloud
    │   └── Ground.cs            # Scrolling ground strip
    ├── Input/
    │   └── InputSnapshot.cs      # Immutable per-frame input record
    ├── Persistence/
    │   ├── HighScoreData.cs      # Score record + JSON source-gen context
    │   └── ScoreStore.cs         # Async JSON load/save of the high score
    ├── Rendering/
    │   ├── Renderer.cs           # SDL window/renderer wrapper (rect drawing)
    │   ├── RgbColor.cs           # Color struct + named palette
    │   └── BitmapFont.cs         # 5x7 procedural pixel font
    └── Exceptions/
        └── SdlException.cs       # Typed SDL error with the failed operation name
```

## Configuration & tuning

Almost every gameplay value lives in `Game/GameConfig.cs` as a constant, so you can tweak the feel without touching logic:

| Constant | Default | Meaning |
|----------|---------|---------|
| `WindowWidth` / `WindowHeight` | `540` / `720` | Window size in pixels |
| `Gravity` | `1700` | Downward acceleration (px/s²) |
| `FlapImpulse` | `-520` | Upward velocity applied on a flap |
| `MaxFallSpeed` | `900` | Terminal fall velocity |
| `GroundScrollSpeed` | `180` | World scroll speed (px/s) |
| `PipeGap` | `170` | Vertical opening between pipes |
| `PipeSpacingPx` | `240` | Horizontal distance between pipes |
| `PipeWidth` | `72` | Pipe width |
| `BirdSize` / `BirdStartX` | `36` / `140` | Bird size and starting X |

## High-score persistence

Progress is stored as JSON in the per-user local application data folder:

- **Windows:** `%LOCALAPPDATA%\FlappyBirdSdl\flappy_highscore.json`
- **Linux:** `~/.local/share/FlappyBirdSdl/flappy_highscore.json`
- **macOS:** `~/Library/Application Support/FlappyBirdSdl/flappy_highscore.json`

Example contents:

```json
{
  "BestScore": 12,
  "TotalRuns": 34,
  "LastPlayed": "2026-07-20T00:00:00+03:00"
}
```

Delete this file to reset your stats.

## Cross-platform / native SDL2 loading

`SdlContext` implements Silk.NET's `INativeContext` and manually resolves the correct SDL2 binary at startup based on the OS and CPU architecture, loading it from:

```
<app dir>/runtimes/<platform>-<arch>/native/<sdl-library>
```

Supported combinations: **Windows** and **Linux** on `x64`/`x86`/`ARM64` (except Linux ARM64, which is explicitly rejected), and **macOS** (universal `libSDL2-2.0.dylib`). Unsupported platforms throw a `PlatformNotSupportedException`.

If the native library ships with the NuGet packages after a `dotnet restore`, this "just works". If you see a load error, make sure the `runtimes/` folder is present next to the executable, or install SDL2 through your OS package manager.

## Troubleshooting

- **`DllNotFoundException` / SDL load failure** — the native SDL2 library couldn't be found. Verify the `runtimes/<rid>/native/` folder exists beside the built executable, or install SDL2 system-wide (e.g. `apt install libsdl2-2.0-0` on Debian/Ubuntu, `brew install sdl2` on macOS).
- **`SDL error in 'Init'` / `'CreateWindow'`** — SDL couldn't initialize video; this usually means there is no display available (e.g. a headless server or a broken graphics setup).
- **Build fails with warnings-as-errors** — `TreatWarningsAsErrors` is enabled; resolve the reported warning rather than disabling the flag.

---

### Notes on generated code

Several rendering/UI helpers (the procedural bird/pipe/cloud/ground drawing, the bitmap font, the color palette and the game-over panel) are marked with `// AI-generated` … `//end of AI-generated` comments to flag which sections were produced with AI assistance.
