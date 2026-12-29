# Duskherd

> Night herding game. You never control the moths, only the lantern they follow. Lead the flock into a moonflower: bigger harvests score far more, but bats and webs punish a big lit flock.

**Play:** http://localhost:3000/duskherd/ (via `docker compose up`; direct dev port 8083) or `dotnet run --project Duskherd.Client`

## Tech Stack

Blazor WASM (.NET 10), canvas drawn from JS, no asset files. Auth, scores and leaderboard come from the portal (slug `duskherd`).

## Status

First build. Published: [alon-shviki/duskherd](https://github.com/alon-shviki/duskherd), image `ghcr.io/alon-shviki/duskherd-client`. Not yet playtested by a person.

## Notes

- [[Games/duskherd/Design/Core Loop|Core Loop]] — rules and tuning numbers
- [[Games/duskherd/Tech/Architecture|Architecture]] — engine contract, portal integration
- [[Games/duskherd/Tasks|Tasks]]
