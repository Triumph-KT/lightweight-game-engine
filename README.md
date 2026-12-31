# Featherforge

A genre-agnostic game engine in Rust for low-end hardware, usable from Python, Go, C#, GDScript, C and C++ through one
stable C interface. It sizes every subsystem from what the machine reports at startup, so one game runs on a workstation
and on an old laptop.

**Playable game built on it:** [Ember Duel](https://outjobbed.siliktech.com/games/ember-duel/), a two-player browser arena
fighter (checked reachable on 2026-12-31) · **Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## Maturity, stated honestly
A large, working engine and one shipped browser game; not a competitor to mature commercial engines. 231 commits between
2026-07-28 and 2026-12-22.
- Works: windowed 3D rendering with physically based lighting through Vulkan, Metal, DirectX 12 and GLES; physics,
  audio, navigation, networking with authority and prediction, saves, a scripting sandbox, asset baking; a headless mode
  for servers and tests; a WebGL build used by Ember Duel.
- Measured gaps: the streaming timings were taken headless, so the graphics-upload half is unmeasured; a call through the
  generic language bridge costs up to 20 microseconds from Python; GPU compute particles have shaders written but no
  code that dispatches them yet.
- A 3D asset-authoring crate, an AI-assisted project orchestrator and a desktop studio exist in the
  same repository; they are secondary to the engine and described in the architecture page only briefly.

## Distinctive
- **One number decides everything expensive.** A hardware probe yields a quality tier (Potato, Low, Medium, High), which
  derives memory budgets, texture sizes, level of detail, voice counts, streaming radius and worker threads.
- **One C interface for every language.** About 300 functions, all reachable by name through one call that takes JSON;
  every language binding is generated from the header, and a test fails if the checked-in bindings differ.
- **Several people, several languages, one game.** Separate programs join a running game over a loopback socket.
- **No C++ of its own.** Some dependencies (zstd, tree-sitter, TLS cryptography, ALSA) compile or link C.

## Stack
Rust · wgpu-hal · Rapier · egui · Rune scripting · C ABI · WebAssembly and WebGL · WebSocket servers

Built on open-source libraries including forte (jobs), shipyard (entities), fyrox-animation, Rapier (physics), polyanya
(navigation), rusty_enet, str0m and iroh (networking), oddio, cpal and fundsp (audio), manifold-rust, Rune and egui.

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
