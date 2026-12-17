<div align="center">

<img src="./assets/profile-banner.svg" width="100%" alt="Cauan Schwamm — Software and Game Engineering" />

### Founder & software / game systems developer

Roblox gameplay · Competitive platforms · Full-stack product engineering

[Portfolio](https://schwamm.withing.workers.dev) · [Public engineering showcase](https://github.com/KyDoCia/Guardian-Showcase)

</div>

## About

I'm Cauan Schwamm (KyDoCia), a Brazil-based developer and founder building multiplayer games, competitive esports products and the systems behind them. My work spans Roblox/Luau gameplay, web applications, backend architecture, security and product design.

I care about how a product feels to its users and how reliably it behaves under real workloads.

## Selected work

| Project | Focus | Stage |
| --- | --- | --- |
| **Guardian** | Server-authoritative Roblox security architecture | [Public engineering sample](https://github.com/KyDoCia/Guardian-Showcase) |
| **VEXOR** | Independent competitive platform: matchmaking, ranked play and competitive operations | Active development |
| **VORVEN** | Esports organization and member platform: recruitment, teams and coaching operations | Active |
| **CATCH THE FLAG** | Roblox 6v6 multiplayer gameplay, round lifecycle and server-authoritative objectives | Development |
| **Horror Template** | First-person camera, R15 locomotion and atmospheric gameplay | Technical prototype |

Most production source code is private. The public Guardian sample is intentionally limited; it is not a distributable anti-cheat.

## Technical focus

- **Game engineering:** Luau, Roblox Studio, Rojo, multiplayer gameplay, combat, NPCs and lifecycle management.
- **Product engineering:** React, TypeScript, Node.js, Vite, APIs and interface systems.
- **Infrastructure:** Cloudflare Workers, D1/SQLite, Discord integrations and Git/GitHub workflows.
- **Reliability:** server authority, access control, abuse prevention, testing, observability and maintainability.

## Engineering principles

- Keep state ownership explicit and validate untrusted input on the server.
- Build systems that can evolve without breaking existing features.
- Prefer reproducible tests and measured evidence over unsupported claims.
- Make product decisions around real user needs and operational constraints.

## Flagship engineering evidence

[Guardian Security Framework — Engineering Showcase](https://github.com/KyDoCia/Guardian-Showcase) documents selected trust boundaries, validation contracts and diagnostic failure semantics.

- [Evidence map](https://github.com/KyDoCia/Guardian-Showcase/blob/main/docs/public-evidence.md): implementation and test coverage mapping.
- [Trust model](https://github.com/KyDoCia/Guardian-Showcase/blob/main/docs/trust-model.md): server authority and explicit invariants.
- [Failure semantics](https://github.com/KyDoCia/Guardian-Showcase/blob/main/docs/failure-semantics.md): bounded diagnostics and failure isolation.

The public sample passed **19/19 tests** and completed three sequential Luau microbenchmarks (180,000 measured operations) in standalone Lune CI. [Inspect the executed run and logs](https://github.com/KyDoCia/Guardian-Showcase/actions/runs/49962146857) · [Original evidence archive](https://github.com/KyDoCia/Guardian-Showcase/actions/runs/49962146857/artifacts/17074951203). Results cover the public sample, not production, Roblox Studio, or an independent audit.

For project discussions and collaboration, see my [portfolio](https://schwamm.withing.workers.dev).

<sub>Software & game engineering · Brazil</sub>
