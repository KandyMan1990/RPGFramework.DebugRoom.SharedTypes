# RPGFramework.DebugRoom.SharedTypes

What a game's module router needs to route the debug room, without depending on the Debug Room package itself.

Requires Unity 6000.7 or newer and RPGFramework.Core.SharedTypes. **Compiled only where `ENABLE_RPG_FRAMEWORK_DEBUG` is
defined**: its assembly carries the define as a constraint, so in a build profile without it there is nothing to
reference, and Unity drops the references to it. Anything of yours that names these types sits inside
`#if ENABLE_RPG_FRAMEWORK_DEBUG`.

- **`IDebugRoomModule`**: the debug room, as Core resolves it.
- **`DebugRoomConstants.MODULE_ID`**: its module id, 255, the top of the range, clear of your own modules.
- **`DebugRoomOutcomes`**: what the room reports as it leaves, for the game's module router to route —
  - `CLOSED`: backed out of; the title follows.
  - `FIELD`: a jump; the field and spawn point are in the `IFieldArgsStore`.
  - `BATTLE`: a battle; its arena and flags are in the `IBattleArgsStore`.
  - `SCENARIO`: a scenario loaded to go; the module it was saved in follows, as after a load.

The default module router routes all four, and the title's `DebugMenuOutcomes.DEBUG_ROOM`, in the Menu shared types.

## Installation

Add these lines to the `dependencies` in your project's `Packages/manifest.json`: the package's own line, and one for
every framework package it uses, each at its release. Unity's Package Manager fetches a git package's dependencies only
from a registry, never from their repositories, so they must be listed too. If another package's list has already added
a line, it is the same line.

```json
"com.rpgframework.core.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.Core.SharedTypes.git#v0.4.0",
"com.rpgframework.debugroom.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.DebugRoom.SharedTypes.git#v0.2.1"
```
