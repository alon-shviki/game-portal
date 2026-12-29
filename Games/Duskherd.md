# Duskherd

> Night herding game. You never control the moths, only the lantern they follow. Lead the flock into a moonflower: bigger harvests score far more, but bats and webs punish a big lit flock.

**Play:** `dotnet run --project Duskherd.Client` (removed from the portal)

## Tech Stack

Blazor WASM (.NET 10), canvas drawn from JS, no asset files. Auth, scores and leaderboard come from the portal (slug `duskherd`).

## Status

Shelved: playtested and judged not fun enough (no attack, indirect control, little to unlock). Repo and image are kept.

## Notes

- [[Games/duskherd/Design/Core Loop|Core Loop]] — rules and tuning numbers
- [[Games/duskherd/Tech/Architecture|Architecture]] — engine contract, portal integration
- [[Games/duskherd/Tasks|Tasks]]
