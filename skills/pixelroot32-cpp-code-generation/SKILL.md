---
name: pixelroot32-cpp-code-generation
description: Generate C++17 code following PixelRoot32 engine conventions, naming patterns, architectural practices, and Doxygen documentation standards. Use when writing or refactoring engine or game C++ source, choosing namespaces and include paths, documenting classes and methods, or routing to a subsystem-specific skill.
license: MIT
compatibility: opencode>=0.1.0
metadata:
  domain: engine
  language: cpp
  platform: cross-platform
  engine_version: "1.16.0"
---

## Overview

Generate C++17 code for PixelRoot32 Game Engine following documented conventions. This skill ensures code consistency with the engine's architecture, style, and patterns.

## Source of Truth

All code generation must reference:
- `docs/architecture/` - Layer docs and subsystem details (memory, physics, projection contracts)
- `docs/api/` - Public API definitions
- `docs/guide/` - Guides and patterns

## Naming Conventions

### Required Rules

- **Classes/structs**: PascalCase (e.g., `PlayerActor`, `GameScene`)
- **Methods/functions**: camelCase (e.g., `update()`, `drawSprite()`)
- **Variables/members**: camelCase (e.g., `deltaTime`, `playerSprite`)
- **No Hungarian notation**: Do not use type prefixes
- **No member prefixes**: Avoid `m_` or `_` prefixes for members

### Namespace Usage

- **Public API namespaces** (stable):
  - `pixelroot32::core`
  - `pixelroot32::core::logging` (see Logging Integration below)
  - `pixelroot32::graphics`
  - `pixelroot32::graphics::ui`
  - `pixelroot32::input`
  - `pixelroot32::physics`
  - `pixelroot32::math`
  - `pixelroot32::gameplay`
  - `pixelroot32::audio` (when `PIXELROOT32_ENABLE_AUDIO=1`)
  - `pixelroot32::networking` (when `PIXELROOT32_ENABLE_NETWORKING=1`; default 0, ESP32 and native only)
  - `pixelroot32::persistence` (when `PIXELROOT32_ENABLE_PERSISTENCE=1`; default 0)

Notes:
- `pixelroot32::math` also carries `ProjectionSpec`, `CellRange` and the projection free functions (see `pixelroot32-projection`).
- `pixelroot32::graphics::particles` exists for emitters and presets (see `pixelroot32-particles`).
- `pixelroot32::gameplay` holds the reusable gameplay building blocks (see `pixelroot32-gameplay-framework`).
- `pixelroot32::networking` and `pixelroot32::persistence` are opt-in modules: their macros default to 0 in `include/platforms/PlatformDefaults.h` and contribute no symbols when off. Wrap every use in `#if PIXELROOT32_ENABLE_NETWORKING` / `#if PIXELROOT32_ENABLE_PERSISTENCE` (see `pixelroot32-networking`, `pixelroot32-persistence`). The microSD slot store adds a second persistence flag, `PIXELROOT32_ENABLE_SD_STORAGE` (ESP32 only, requires the module flag), and its own `#if` guard.

- **Internal namespaces** (do NOT use directly):
  - `pixelroot32::platforms` (plus `platforms::config`, `platforms::mock`)
  - `pixelroot32::internal`
  - `pixelroot32::detail`

- **Alias recommended** for internal implementation:
  ```cpp
  namespace pr32 = pixelroot32;
  ```

## C++17 Requirements

### Mandatory Patterns

- Use `std::unique_ptr` for exclusive ownership
- Use `std::string_view` for non-owning string parameters (NOT `const std::string&`)
- Use `std::optional` for values that may not exist
- Use `[[nodiscard]]` for functions where return value must not be ignored
- Use `constexpr` for compile-time constants
- Use `if constexpr` for compile-time branching

### Forbidden Patterns

- Avoid RTTI and exceptions
- Avoid `new` or `malloc` in game loop (`update` or `draw`)
- Avoid `std::string` copies; use `std::string_view`
- Avoid dynamic allocation in hot paths

## Class Structure Order

Always order class members as:
1. Public members
2. Protected members
3. Private members

## Include Guidelines

- User code includes headers ONLY from `include/`
- Headers in `src/` implement against `include/` — `include/` never reaches into `src/`

## Splitting files and behavior-preserving refactors

When a file or class grows too large to maintain, split it without changing
behavior, RAM or the frame budget:

- **Split by responsibility into translation units, not into new classes.**
  One class keeps its declaration in one header and can spread its method
  definitions over several `.cpp` files in the same namespace. Keep class
  layout, member count and `sizeof` unchanged; do not add virtual dispatch,
  pimpl or wrapper objects to a game class just to split a file.
- **Shared lookup tables live in one `.cpp` behind a non-inline accessor.**
  A `static` table or an `inline` header accessor can be duplicated in every
  translation unit, or dropped when nothing in its own unit references it
  (link error). Put the table in one `.cpp` (anonymous namespace) and expose
  it through a non-inline function with external linkage declared in the header.
- **Group repeated constants in a small named-namespace header** (palette,
  tile geometry, level tables) instead of redefining them per file; use named
  constants such as `TILE_SIZE` instead of literals like `16`.
- **Resolve names once, then compare ids.** Command-line or scenario names
  used per frame are parsed once into an `enum class` id; hot paths switch on
  the id and never compare `std::string`.
- **Prefer data tables to long `if/else` chains** for static mappings
  (scenario name + default frames, level visuals, music cues). Keep stateful
  or one-off cases in a short `switch` beside the table.
- **Confine qualification churn to the `.cpp`.** Headers keep fully-qualified
  names; `.cpp` files shorten with file-local `using` declarations.
- **Keep tool-only indirection out of gameplay.** Function pointers or
  table-driven hooks are fine for host tools; gameplay hot paths use direct
  calls and `constexpr` data.
- **Carry the comments that explain staging and tuning.** When moving blocks
  into tables or functions, keep each comment with its row or branch; they
  record why a value exists.
- **Verify by output, not by compile alone.** Capture tool output (bench
  scenarios, CSV, captures) before the move and diff it after; build every
  target that includes the changed files (native, bench, ESP32 envs). A move
  that changes `entities`, `final`, `sizeof` RAM totals or frame timing is a
  behavior change.

## Tool-only and debug code

Host tools, benchmarks and debug hooks must cost nothing on ESP32:

- **Gate the whole tool with the macro that selects it** (`PLATFORM_BENCH` in a
  game project, `PIXELROOT32_DEBUG_MODE` for engine logging/overlay). Put the
  guard in every `.cpp` the tool owns, not only in the entry header: PlatformIO
  compiles all `src/**/*.cpp` in every environment.
- **Keep tool entry points beside the other platform entries**
  (`src/platforms/<tool>.h` in a game project, `src/platforms/<tool>/` for its
  helpers); `main.cpp` only selects between platform entry headers.
- **Expose deterministic driver state through narrow scene hooks**
  (`worldState()`, `setInputOverride()`, inline `debug*()` setters) and keep
  the driver logic outside the game class.
- **Share host-side parsing helpers** (for example level-id parsing) in one
  small header under `platforms/` instead of copying the argument chain into
  every entry point.
- Tool code may use `std::vector`, `std::string` and `FILE*`; that exception
  never extends to engine or game runtime code.

## Code Generation Examples

### Entity Definition

```cpp
// Correct
class Player : public pixelroot32::core::Actor {
public:
    void update(unsigned long deltaTime) override {
        // Movement logic
    }
    
    void draw(pixelroot32::graphics::Renderer& renderer) override {
        renderer.drawSprite(playerSprite, static_cast<int>(x), static_cast<int>(y), Color::White);
    }
    
private:
    pixelroot32::graphics::Sprite playerSprite;
};
```

### Scene Definition

```cpp
class GameScene : public pixelroot32::core::Scene {
public:
    void init() override {
        Scene::init();   // idempotent — resetState() + physicsScheduler.init()
        player = std::make_unique<Player>(100, 100, 16, 16);
        addEntity(player.get());
    }

    void resetState() noexcept override {
        player.reset();          // release BEFORE base reset
        Scene::resetState();
    }

private:
    std::unique_ptr<Player> player;
};
```

### Scalar Usage

```cpp
// CORRECT - Use Scalar for all math
#include <math/Scalar.h>
using namespace pixelroot32::math;

Scalar speed = toScalar(2.5f);
Vector2 velocity = {toScalar(0.0f), toScalar(0.0f)};

// Convert to int only at render time
renderer.drawSprite(sprite, static_cast<int>(x), static_cast<int>(y), Color::White);
```

## Subsystem Skills

This table is the **canonical routing table** for the skill catalog. Other cross-cutting skills (`pixelroot32-memory-optimization`, `pixelroot32-testing`) must point here instead of restating it.

For subsystem-specific code generation, use the specialized skills:

| Subsystem | Skill | Use When |
|-----------|-------|----------|
| Camera | `pixelroot32-camera2d` | Camera logic, effects, parallax |
| Audio | `pixelroot32-audio` | Sound, music, voice pooling |
| Rendering | `pixelroot32-sprite-renderer` | Sprites, tilemaps, dirty regions |
| Physics | `pixelroot32-physics` | Collision, actors, spatial grid |
| UI | `pixelroot32-ui-system` | Layouts, widgets, touch integration |
| Scenes | `pixelroot32-scene-manager` | Scene lifecycle, transitions |
| Input | `pixelroot32-touch-input` | Touch events, state machine |
| Particles | `pixelroot32-particles` | Emitters, presets |
| Entities | `pixelroot32-entity-actor` | Actor types, lifecycle |
| Projection | `pixelroot32-projection` | Isometric, oblique or any non-axis-aligned view: `ProjectionSpec`, cell↔screen math, depth sorting, projected `drawTileMap`, projected room rects (`buildRoomGraph` with a projection, `roomProjection`), projected camera bounds |
| Gameplay framework | `pixelroot32-gameplay-framework` | `pixelroot32::gameplay` building blocks: `GridSpec`/`GridMotion` grid-locked movement, `RoomGraph`/`RoomData`/`RoomLayer`/`buildRoomGraph` (orthogonal and projected) screen-by-screen rooms, `StateMachine`, `ObjectPool<T,N>`, `GameplayEventBus`, `InteractionComponent`/`InteractionTracker` |
| Networking | `pixelroot32-networking` | ESP-NOW peer-to-peer multiplayer (`PIXELROOT32_ENABLE_NETWORKING`): `NetSession` discovery and reliable delivery, `NetTransport` backends (`ESP32EspNowTransport`, `LoopbackTransport`), `NetCounter` shared state |
| Persistence | `pixelroot32-persistence` | Settings and save slots (`PIXELROOT32_ENABLE_PERSISTENCE`): `IKeyValueStore`/`ISlotStore`, `StoreResult`, `RecordCodec` envelope, `PersistenceService`, NVS / host-file / memory adapters; save slots on a microSD card (`PIXELROOT32_ENABLE_SD_STORAGE`, ESP32): `SdSlotStore`, `SdConfig` |
| Dialog | `pixelroot32-dialog` | Branching dialogue and choice menus: `DialogRunner` headless state machine, `DialogLine`/`DialogChoice` flash scripts, `DialogBox` panel, speaker portraits, selection caret |
| Tilemap Editor export | `pixelroot32-tilemap-editor-export` | Consuming a generated scene/tileset: file shape and namespace, export options, depth-guard split, `TILESET_FOOT_Y`, precomputed span tables, zero-extent slot 0, isometric room maps, re-export cycle |

For memory patterns and ESP32 constraints, see `pixelroot32-memory-optimization`. For creating a new game project from scratch (PlatformIO scaffold, platform entry points, minimal scene), see `pixelroot32-game-scaffold`.

## Tilemap Editor export contract

Exported scene headers, tilesets and palettes are **generated data, not code you maintain**: a re-export overwrites them. The full contract — generated file shape, export options, the isometric depth-guard split, cell stride, `TILESET_FOOT_Y`, precomputed span tables, zero-extent slot 0, the three `static_assert`s, room maps and the re-export cycle — lives in **`pixelroot32-tilemap-editor-export`**. Read it before wiring or "fixing" an export.

Three rules that still belong to this skill, because they are about code you write around the export:

- **Never edit the generated files.** Game code, layout rules and gameplay data live in your own files; the editor owns `<namespace>_<scene>.{h,cpp}` and the palette header.
- **Geometry outside the sprite-format guard, and `inline constexpr` for constants that cross translation units.** Gameplay places actors on cells where no tile draws, so gating the projection on `PIXELROOT32_ENABLE_4BPP_SPRITES` breaks a 4bpp-off build; an internal-linkage constant cannot initialise a consumer's own `constexpr`.
- **A `uint8_t` tileset pool, never `uint16_t` art through `reinterpret_cast<const uint8_t*>`.** The wider pool silently assumes a little-endian target.

## Logging Integration

One API for ESP32 (`Serial.print`) and native (`printf` + `fflush`). Header: `include/core/Log.h`. Namespace: `pixelroot32::core::logging`.

```cpp
#include <core/Log.h>
using namespace pixelroot32::core::logging;

log("Player position: %d, %d", static_cast<int>(x), static_cast<int>(y));
log(LogLevel::Warning, "Low memory: %d bytes", freeRAM);
```

### Two gates, both from one macro

| Gate | Source | When off |
|------|--------|----------|
| `PIXELROOT32_DEBUG_MODE` | `-DPIXELROOT32_DEBUG_MODE` in `build_flags`, or `EngineConfig.h` | `log()` resolves to an inline no-op — no formatting, no output, zero cost |
| `platforms::config::EnableLogging` | derived from that same macro in `EngineConfig.h` | `logInternal` skips formatting and output |

Enable logging with `-DPIXELROOT32_DEBUG_MODE` and nothing else. Never wrap a `log()` call in `#ifdef PIXELROOT32_DEBUG_MODE`: the API already compiles to a no-op in release, so the guard only duplicates logic.

### Levels are labels, not a filter

| Level | Prefix | Use |
|-------|--------|-----|
| `LogLevel::Info` | `[INFO] ` | Default when the level is omitted; state and lifecycle |
| `LogLevel::Profiling` | `[PROFILING] ` | Timing, FPS, transfer cost — the engine's own profiler output uses it |
| `LogLevel::Warning` | `[WARN] ` | Recoverable degradation, capacity limit reached |
| `LogLevel::Error` | `[ERROR] ` | Failed init, unrecoverable setup |

There is **no runtime threshold and no compile-time level cutoff**: every level prints whenever logging is enabled. Passing `Warning` suppresses nothing — it only changes the prefix. To silence a message, delete it or gate it yourself.

### Hard limits and costs

- **255 bytes per message, silently.** `logInternal` formats into a fixed `char buffer[256]` with `vsnprintf` and never checks the return value. Longer messages truncate with no warning and no error path — split them.
- **printf-style only.** No `std::string`, no `std::string_view` argument, no stream operators. Specifiers follow `vsnprintf`.
- **`%f` is supported.** The framework (`platform-espressif32` 8.0.0 → Arduino core 3.3.12 / ESP-IDF 5.5.5) builds `esp32` and `esp32c3` with `CONFIG_NEWLIB_NANO_FORMAT` off, so full newlib formatting — `%f`, `%.2f`, `%e` — is linked in. Do NOT add `-u _printf_float` to `build_flags`; it is unnecessary here.
- **Three platform writes per message** (prefix, body, newline): three blocking `Serial.print` calls on ESP32, `printf` + `fflush` per call on native. There is no throttling, rate-limiting or batching API.
- **Never log from `update()` or `draw()` on a per-frame path.** Serial at 115200 baud costs milliseconds; one per-frame log destroys the frame budget. Log on state changes, on init, and at most once per second for counters — throttled by your own code.
- `logging::platformPrint(text)` writes raw text with no level prefix and no trailing newline, for output that `log()` would decorate.

### Do not include `platforms/PlatformLog.h`

`include/platforms/PlatformLog.h` is a stale duplicate: it redeclares `levelToString` and `platformPrint` as `inline`, omits `LogLevel::Profiling` from its switch, and has no includers anywhere in the engine. The real definitions live in `src/platforms/PlatformLog.cpp`, so including that header collides with them. Include only `core/Log.h`.

`namespace pr32 = pixelroot32;` appears inside engine `.cpp` files; it is a file-local alias, not public API. Write `pixelroot32::core::logging::log` or declare your own `using` in your own scope.

## Documentation (Doxygen)

Documentation is part of code generation: every new or edited public class, struct or method ships with its Doxygen block.

### Rules

- **Location**: documentation lives in the header (`.h`), never in the implementation (`.cpp`). The header is the single source of truth.
- **Format**: `/** ... */` block comments.
- **Classes/structs**: `@class` (or `@struct`) plus `@brief`.
- **Methods**: `@brief` always, one `@param` per parameter, and `@return` whenever the return type is not `void`.
- **Language**: documentation is written in English even when the prompt is in another language, unless explicitly requested otherwise.
- Defaulted virtuals (e.g. an empty-by-default hook such as `flushPendingTransfers()`) are documented like any other method — state the contract for overriders; subsystem semantics belong to the owning skill (for `DrawSurface`, `pixelroot32-sprite-renderer`).

### Example

Reference header: `include/graphics/DrawSurface.h`.

```cpp
/**
 * @class DrawSurface
 * @brief Abstract interface for platform-specific drawing operations.
 *
 * This class defines the contract for any graphics driver.
 */
class DrawSurface {
public:
    /**
     * @brief Draws a filled rectangle.
     * @param x Top-left X coordinate.
     * @param y Top-left Y coordinate.
     * @param width Width of the rectangle.
     * @param height Height of the rectangle.
     * @param color The fill color in RGB565 format.
     */
    virtual void drawFilledRectangle(int x, int y, int width, int height, uint16_t color) = 0;

    /**
     * @brief Checks if the surface is initialized.
     * @return true if initialized, false otherwise.
     */
    virtual bool isInitialized() const = 0;
};
```

### Generating the docs

```bash
# Run Doxygen generation (if configured)
doxygen Doxyfile
```

For subsystem API details and composition patterns while documenting, route through the canonical routing table above.

## Constraints

- Do NOT generate code that violates documented APIs
- Do NOT assume un documented behavior
- Do NOT use internal namespaces
- Do NOT create runtime allocations in game loop
- Always use fully-qualified names in headers

## Agent Constraints
- **Language Restrictions:** YOU MUST NOT use C++ exceptions (`try`, `catch`, `throw`). The `-fno-exceptions` flag is strictly enforced.
- **RTTI:** YOU MUST NOT use RTTI (`dynamic_cast`, `typeid`).
- **Documentation Rules:** Every generated comment MUST explain the *WHY* (the intent behind the code), not just the *WHAT* (what the code does).
- **Logging in the loop:** YOU MUST NOT call `log()` from `update()` or `draw()` on a per-frame path — output is blocking on ESP32 and there is no throttling API (see Logging Integration).
