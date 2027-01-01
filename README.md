# Roblox DevKit

[![Luau tests](https://github.com/trollfoxy19/roblox-devkit/actions/workflows/tests.yml/badge.svg)](https://github.com/trollfoxy19/roblox-devkit/actions/workflows/tests.yml)

Small, dependency-free Luau modules for server-side Roblox game systems. Early development; not production-audited.

| Module | Purpose |
| --- | --- |
| RateLimiter | Token bucket for server-controlled action keys |
| Inventory | Capacity-limited in-memory item storage |
| Cooldown | Per-key action cooldowns |

## Getting started

Copy the desired source file into a ModuleScript in ServerScriptService. See [rate limiting](docs/rate-limiter.md), [cooldowns](docs/cooldown.md), and [game systems](docs/game-systems.md) for integration guidance.

## Testing

Install the standalone Luau CLI and run each tests/*.spec.luau file from the repository root. GitHub Actions also builds the CLI and runs the suite.

## Contributing

Independent testing in Roblox Studio, reproducible bugs, and small improvements are welcome. See [open issues](https://github.com/trollfoxy19/roblox-devkit/issues) and [contribution guidelines](CONTRIBUTING.md). Please report actual results, including failures.

This is an independent community project, not affiliated with Roblox Corporation.
