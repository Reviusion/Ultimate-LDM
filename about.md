# Ultimate LDM

A small Geode mod that hides non-critical objects behind the player to reduce visual clutter and improve performance on heavy decoration levels.

## How it works

Every few frames, the mod checks objects behind the player. Gameplay-critical objects like orbs, pads, portals, triggers and coins are never touched. Hidden objects are restored when the level resets, quits, or the mod is disabled.

You can adjust the cull distance and check interval in the mod settings.