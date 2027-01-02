# Unreal Cpp Gameplay Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Restrictionneuncover%2Funreal-cpp-gameplay-kit-0A66C2?logo=github)](https://skills.sh/Restrictionneuncover/unreal-cpp-gameplay-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Restrictionneuncover/unreal-cpp-gameplay-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Restrictionneuncover/unreal-cpp-gameplay-kit)

Production-ready AI coding agent skills for **Unreal Cpp Gameplay Kit** (`cpp`, `game-dev`, `shaders`, `unreal`, `unreal-engine`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@cpp -y
node .agents/skills/cpp/scripts/check-cpp.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit -y
node .agents/skills/cpp/scripts/check-cpp.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@cpp -y` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |
| 2 | **[`game-dev`](./skills/game-dev/SKILL.md)** | Game Engines & Dev | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@game-dev -y` | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clampi... |
| 3 | **[`shaders`](./skills/shaders/SKILL.md)** | Web 3d And Shaders | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@shaders -y` | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`d... |
| 4 | **[`unreal`](./skills/unreal/SKILL.md)** | AAA Game Gameplay Architecture | [`check-unreal.mjs`](./skills/unreal/scripts/check-unreal.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@unreal -y` | Production Unreal C++ multiplayer gameplay engineering covering authoritative `UActorComponent` state, `DOREPLIFETI... |
| 5 | **[`unreal-engine`](./skills/unreal-engine/SKILL.md)** | Engine Subsystems & Rendering | [`check-unreal-engine.mjs`](./skills/unreal-engine/scripts/check-unreal-engine.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@unreal-engine -y` | Production Unreal Engine 5.5 architecture covering `UWorldSubsystem` lifecycle orchestration, hitch-free `FStreamab... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/cpp/scripts/check-cpp.mjs --json
node skills/cpp/scripts/check-cpp.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
