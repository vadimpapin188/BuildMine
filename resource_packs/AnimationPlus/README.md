# Animation+ | Vanilla Motion

Experimental Minecraft Bedrock resource pack source for **26.70**.

## Included animation states
- Idle breathing
- Walk cycle
- Faster run cycle
- Airborne pose
- Swimming motion
- Hurt reaction
- Crouch pose

## Textures
No texture files are included or replaced. The player entity definition references vanilla Minecraft textures.

## Important compatibility note
This is an experimental player-entity override. Bedrock's player entity definition can vary by game version and platform. Replacing it may affect skin parts, capes, held items, or rendering. Test in a copy of a world and disable the pack if anything renders incorrectly.

## Not implemented yet
Weather is controlled by the game world/rendering engine rather than the player animation controller. Custom weather visuals, splash effects, and first-person camera motion are not included in this first source build.

## Installation
Copy the `AnimationPlus` folder into the Bedrock `resource_packs` directory, then activate it in the world's Resource Packs settings. This repository stores the source folder; it is not yet a packaged `.mcpack`.
