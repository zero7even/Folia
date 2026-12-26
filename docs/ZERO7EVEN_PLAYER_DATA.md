# Zero7even Player Data Storage

## Goal

Provide one extensible, per-player storage file for Zero7even-specific data. The first consumer is the additional half of the 54-slot Ender Chest.

## Storage location

Primary-world storage path: `<world>/players/zero7even/<player-uuid>.dat`.

Files use compressed NBT and UUID filenames. Player names are never used as storage identifiers.

## File schema

Each player has one root compound with a schema version and one compound per feature:

```nbt
{
  DataVersion: 1,
  EnderChest: {
    Items: [
      { Slot: 0b, ... }
    ]
  }
}
```

The EnderChest.Items slot values are relative to the additional section: 0–26 represent visible Ender Chest slots 28–54. Other Zero7even systems must use their own top-level compound and must not overwrite unrelated compounds.

## Ender Chest persistence contract

- The vanilla Ender Chest storage remains 27 slots and remains in normal player NBT (`player.dat`).
- The visible Ender Chest is expanded to 54 slots.
- Visible slots 1–27 continue to use the vanilla player-data path without format changes.
- Visible slots 28–54 are stored only in the player's `zero7even/<uuid>.dat` file.
- The extra section is loaded before the player can interact with the Ender Chest.
- Saving the extra section must not rewrite or migrate the vanilla 27-slot data.
- No legacy backup/restore mechanism is introduced for the extra slots.

## Threading and I/O requirements

Folia regions must not perform blocking filesystem I/O. Reads and writes must use a dedicated asynchronous I/O executor, with per-player ordering so an older save cannot overwrite a newer save. Player lifecycle transitions (login, save, quit, shutdown) must coordinate with pending reads/writes. NBT snapshots must be captured safely on the owning player/region context before being handed to the I/O executor; asynchronous tasks must not access live inventory state.

Writes should use a temporary file followed by an atomic replace where supported. A failed read must not silently clear existing inventory data; a failed write must be logged with the player's UUID and path.

## Implementation sequence

1. Expand the Ender Chest container/menu to 54 visible slots while preserving the vanilla 27-slot persistence representation.
2. Add a reusable Zero7even player-data storage service rooted at `<world>/players/zero7even`.
3. Load the extra Ender Chest section during player initialization before interaction is possible.
4. Snapshot and asynchronously save the extra section on player saves, disconnect, and orderly shutdown.
5. Add tests for empty files, missing files, corrupt files, repeated saves, concurrent lifecycle events, and restart persistence.
6. Verify that the first 27 slots remain compatible with vanilla player NBT and that the extra 27 slots never appear in `player.dat`.

## Non-goals

- Do not change the normal `player.dat` format for vanilla inventory or the first 27 Ender Chest slots.
- Do not add automatic migration from any previous custom backup format.
- Do not couple this storage service to a single feature; future systems may add their own top-level NBT compounds.
