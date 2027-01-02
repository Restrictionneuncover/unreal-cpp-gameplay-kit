# Unreal Cpp Gameplay Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Restrictionneuncover%2Funreal-cpp-gameplay-kit-0A66C2?logo=github)](https://skills.sh/Restrictionneuncover/unreal-cpp-gameplay-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Restrictionneuncover/unreal-cpp-gameplay-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Restrictionneuncover/unreal-cpp-gameplay-kit)

Production-ready AI coding agent skills for **Unreal Cpp Gameplay Kit** (`unreal-engine`, `unreal`, `cpp`, `game-dev`, `shaders`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@unreal-engine -y && node .agents/skills/unreal-engine/scripts/check-unreal-engine.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit -y && node .agents/skills/unreal-engine/scripts/check-unreal-engine.mjs --json
npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill unreal-engine --skill unreal -y && node .agents/skills/unreal-engine/scripts/check-unreal-engine.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`unreal-engine`](./skills/unreal-engine/SKILL.md)** | Engine Subsystems & Rendering | [`check-unreal-engine.mjs`](./skills/unreal-engine/scripts/check-unreal-engine.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@unreal-engine -y && node .agents/skills/unreal-engine/scripts/check-unreal-engine.mjs --json` | Production Unreal Engine 5.5 architecture covering `UWorldSubsystem` lifecycle orchestration, hitch-free `FStreamab... |
| 2 | **[`unreal`](./skills/unreal/SKILL.md)** | AAA Game Gameplay Architecture | [`check-unreal.mjs`](./skills/unreal/scripts/check-unreal.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@unreal -y && node .agents/skills/unreal/scripts/check-unreal.mjs --json` | Production Unreal C++ multiplayer gameplay engineering covering authoritative `UActorComponent` state, `DOREPLIFETI... |
| 3 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@cpp -y && node .agents/skills/cpp/scripts/check-cpp.mjs --json` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |
| 4 | **[`game-dev`](./skills/game-dev/SKILL.md)** | Game Engines & Dev | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@game-dev -y && node .agents/skills/game-dev/scripts/check-game-dev.mjs --json` | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clampi... |
| 5 | **[`shaders`](./skills/shaders/SKILL.md)** | Web 3d And Shaders | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx -y skills add Restrictionneuncover/unreal-cpp-gameplay-kit@shaders -y && node .agents/skills/shaders/scripts/check-shaders.mjs --json` | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`d... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/unreal-engine/scripts/check-unreal-engine.mjs --json
node skills/unreal-engine/scripts/check-unreal-engine.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
