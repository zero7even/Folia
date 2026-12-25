# Native 54-Slot Player Ender Chest

**Status:** Implemented and manually tested  
**Date:** 2026-12-25  
**Branch:** `feature/folia-large-enderchest-54`

## Overview

Folia's player Ender Chest is expanded from 27 to 54 slots as a native six-row inventory. The change uses the player's existing Ender Chest container and player-data persistence path; it does not introduce a separate database, YAML file, or sidecar storage.

## Implementation

- `folia-server/minecraft-patches/features/0099-Native-54-slot-ender-chest.patch`
  - Changes `PlayerEnderChestContainer` capacity from 27 to 54.
  - Opens the player's Ender Chest container using a six-row `GENERIC_9x6` chest menu.
- `folia-api/paper-patches/features/0099-Native-54-slot-ender-chest-api.patch`
  - Updates Bukkit `InventoryType.ENDER_CHEST` to a default size of 54 and `MenuType.GENERIC_9X6`.

The existing first 27 slots retain their original positions. The additional slots are part of the same player Ender Chest container and are persisted through the existing player-data mechanism.

## Build verification

The local Gradle build completed successfully:

- Command: `./gradlew.bat --no-configuration-cache :folia-server:createPaperclipJar`
- Result: `BUILD SUCCESSFUL`
- Build time reported: 1 minute 52 seconds.
- 100 deprecation/removal warnings were reported; no build failure occurred.

Generated artifacts:

- `folia-server/build/libs/folia-bundler-26.3.local-SNAPSHOT.jar`
- `folia-server/build/libs/folia-paperclip-26.3.local-SNAPSHOT.jar`
- `folia-server/build/libs/folia-server-26.3.local-SNAPSHOT.jar`

The Paperclip artifact was used for the separate test server.

## Manual test results

The project owner confirmed that the test sequence completed successfully:

- Ender Chest opens with 54 slots.
- The original 27 slots remain usable.
- Slots 28–54 are usable.
- An item placed in slot 54 remains after a normal server shutdown and restart.
- Existing 27-slot Ender Chest data remains intact.
- The tested Ender Chest interaction works in the test server.

These are manual test results, not automated test-suite results.

## Scope and deployment note

The change is intended to keep Ender Chest contents in the native player data under the existing `EnderItems` persistence path. Deploy the built Folia artifact only after backing up the server and validating the target server environment.
