---
name: obsidian-vault
description: Search, create, and manage notes in the portal Obsidian vault with wikilinks. Use when the user wants to find, create, or organize notes in Obsidian.
---

# Obsidian Vault — Portal

## Vault location

`/home/alon/Desktop/projects/game/`

Each game repo has its own vault with `Notes/` inside it; the portal vault reaches those notes through a symlink.

```
Home.md            ← dashboard
Roadmap.md
Design/            ← portal design notes
Tech/              ← portal tech notes
Games/
  <Game Name>.md   ← hub page per game
  <game-folder>/   ← SYMLINK into ~/Desktop/projects/<game-folder>/Notes
```

## Naming conventions

- **Title Case** for note filenames.
- Notes are organized into `Design/` and `Tech/` folders — not flat.
- `Games/<Game Name>.md` is the hub/index page per game.

## Linking

- Use Obsidian `[[wikilinks]]`: `[[Tech/Architecture]]`.
- Link into game notes via the symlink path (no `/Notes` segment):
  `[[Games/Bullet-Heaven/Design/Core Loop|Core Loop]]`.
- Add related-note links at the bottom of each note.
- Never duplicate a game note here — it lives in the game's own vault.

## Workflows

### Search
```bash
find -L "/home/alon/Desktop/projects/game/" -name "*.md" | grep -i "keyword"   # by filename
grep -Rl "keyword" "/home/alon/Desktop/projects/game/" --include="*.md"        # by content
```
Or use the Grep/Glob tools on the vault path.

### Create a note
1. Title Case filename in the right folder (`Design/` or `Tech/`).
2. Write the content.
3. Add `[[wikilinks]]` to related notes at the bottom.

### Find backlinks
```bash
# matches bare, aliased ([[Note Title|X]]), and path-qualified ([[Folder/Note Title]]) links
grep -Rl "\[\[[^]]*Note Title" "/home/alon/Desktop/projects/game/" --include="*.md"
```

## Symlink Rule

`Games/<game-folder>` is a symlink to the game's `Notes/` folder only — not the full repo. This keeps code files out of the portal vault index.

Create the symlink when adding a new game:
```bash
ln -s ~/Desktop/projects/<game-folder>/Notes ~/Desktop/projects/game/Games/<game-folder>
```

## app.json — Always Set This

Every vault (portal and each game) must have `.obsidian/app.json` with:
```json
{
  "userIgnoreFilters": ["node_modules", "bin", "obj"]
}
```
Prevents build artifacts from polluting the file index. Add more folders if the game stack generates other output dirs.

## Gitignore Rule

`.obsidian/` is gitignored in this repo and in every game repo. Obsidian writes personal workspace state (open tabs, cache, window layout) into it — that's per-machine, never shared. The `app.json` above is recreated when needed.
