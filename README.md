# Unreal Engine 5 C++ Gameplay Ability Systems & Rendering Subsystems

Unreal Engine 5 C++ Gameplay Ability Systems & Rendering Subsystems — production Agent Skills (unreal-engine, unreal, cpp, game-dev, shaders) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `Restrictionneuncover/unreal-cpp-gameplay-kit`
- **Skills**: 5 domain-native Agent Skills
- **Stacks**: C++ / Unreal Engine 5.5, UWorldSubsystem, FStreamableManager & TSoftObjectPtr Streaming (1), C++ / Unreal Gameplay Framework, UActorComponent Replication, DOREPLIFETIME & Server RPCs (1), C++20 / RAII Ownership, std::span Bounds Safety, std::stop_token & Bounded Queues (1), C++20 / Real-Time Fixed-Timestep Simulation Engine (1), GLSL 450 / HLSL Physically Based Rendering (Cook-Torrance GGX & Specular AA) (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit
```

List available skills or install specific skills selectively:

```bash
npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --list
npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill unreal-engine
npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill unreal-engine --skill unreal
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`unreal-engine`](./skills/unreal-engine/SKILL.md) | Unreal Engine | Engine Subsystems & Rendering | C++ / Unreal Engine 5.5, UWorldSubsystem, FStreamableManager & TSoftObjectPtr Streaming | [`check-unreal-engine.mjs`](./skills/unreal-engine/scripts/check-unreal-engine.mjs) | `npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill unreal-engine` |
| 2 | [`unreal`](./skills/unreal/SKILL.md) | Unreal | AAA Game Gameplay Architecture | C++ / Unreal Gameplay Framework, UActorComponent Replication, DOREPLIFETIME & Server RPCs | [`check-unreal.mjs`](./skills/unreal/scripts/check-unreal.mjs) | `npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill unreal` |
| 3 | [`cpp`](./skills/cpp/SKILL.md) | C++ | High-Performance Systems Languages | C++20 / RAII Ownership, std::span Bounds Safety, std::stop_token & Bounded Queues | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill cpp` |
| 4 | [`game-dev`](./skills/game-dev/SKILL.md) | Game Dev | Game Engines & Dev | C++20 / Real-Time Fixed-Timestep Simulation Engine | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill game-dev` |
| 5 | [`shaders`](./skills/shaders/SKILL.md) | Shaders | Web 3d And Shaders | GLSL 450 / HLSL Physically Based Rendering (Cook-Torrance GGX & Specular AA) | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx skills add Restrictionneuncover/unreal-cpp-gameplay-kit --skill shaders` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`unreal-engine`](./skills/unreal-engine/SKILL.md) | Production Unreal Engine 5.5 architecture covering `UWorldSubsystem` lifecycle orchestration, hitch-free `FStreamableManager` async asset loading, `TSoftObjectPtr` memory budgets, and Lumen/Nanite profiling. | [Architecture](./skills/unreal-engine/references/architecture-rules.md) · [Checklist](./skills/unreal-engine/references/verification-checklist.md) |
| [`unreal`](./skills/unreal/SKILL.md) | Production Unreal C++ multiplayer gameplay engineering covering authoritative `UActorComponent` state, `DOREPLIFETIME_CONDITION` replication, validated Server RPCs, and deterministic `OnRep` notifications. | [Architecture](./skills/unreal/references/architecture-rules.md) · [Checklist](./skills/unreal/references/verification-checklist.md) |
| [`cpp`](./skills/cpp/SKILL.md) | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning buffer views, cooperative `std::stop_token` cancellation, and bounded queues. | [Architecture](./skills/cpp/references/architecture-rules.md) · [Checklist](./skills/cpp/references/verification-checklist.md) |
| [`game-dev`](./skills/game-dev/SKILL.md) | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clamping, decoupled render interpolation, and zero-allocation hot loops. | [Architecture](./skills/game-dev/references/architecture-rules.md) · [Checklist](./skills/game-dev/references/verification-checklist.md) |
| [`shaders`](./skills/shaders/SKILL.md) | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`dFdy` geometric specular anti-aliasing, NaN-safe denominators, and low-divergence math. | [Architecture](./skills/shaders/references/architecture-rules.md) · [Checklist](./skills/shaders/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
unreal-cpp-gameplay-kit/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── unreal-engine/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-unreal-engine.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/unreal-engine/scripts/check-unreal-engine.mjs
node skills/unreal-engine/scripts/check-unreal-engine.mjs --json --cwd .
node skills/unreal-engine/scripts/check-unreal-engine.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Restriction Neunc Over. See [LICENSE](./LICENSE).
