# Cinderhook

> Grapple-hook tower climber. Swing up a generated furnace tower, shoot and dive-kick its creatures, and stay ahead of the lava. Kills made in the air multiply the score.

**Repo:** [alon-shviki/cinderhook](https://github.com/alon-shviki/cinderhook)
**Play:** http://localhost:3000/cinderhook/ (via `docker compose up`; direct dev port 8083) or `dotnet run --project Cinderhook.Client`

## Tech Stack

Blazor WASM (.NET 10), canvas drawn from JS, synthesized sound, no asset files. Auth, scores and leaderboard come from the portal (slug `cinderhook`).

## Status

Core slice playable and playtested once. Next: upgrades, more enemies and weapons, bosses.

## Notes

- [[Games/cinderhook/Design/Core Loop|Core Loop]] — rules and physics numbers
- [[Games/cinderhook/Tech/Architecture|Architecture]] — engine contract, controls
- [[Games/cinderhook/Tasks|Tasks]]
