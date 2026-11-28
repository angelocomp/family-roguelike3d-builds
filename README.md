# Family Dungeon — playable builds

This repository holds **only approved, playable Windows builds** of Family Dungeon.
It exists so that a player can keep the game up to date without a development
checkout: the game's source, branches and work in progress are in a private
repository and are not published here.

## What is in a release

- `FamilyRoguelike3D-<version>.zip` — the game. One executable with its data
  embedded, `version.txt` beside it. Unzip anywhere; it needs no installer and no
  runtime.
- `FamilyRoguelike3D-Setup.zip` — the one-time installer that puts a **Play Latest**
  shortcut on the Desktop and fetches the newest build. Run `install.cmd` inside it.
- `latest.txt` — the manifest the Play Latest launcher reads: version, file name,
  SHA-256 and download URL.

The launcher verifies the SHA-256 of every download, installs each build into its own
folder, keeps the previous build for recovery, and never touches saved games.

## Not here

No source code, no development branches, no plans, no issues, no credentials and no
personal data. This is not an open-source release of the game.

## Licences and attribution

The engine is Godot 4 (MIT). Art and data are CC0 or CC-BY-4.0 with attribution, as
recorded in the game's own `ATTRIBUTION.md` in the private source repository.
