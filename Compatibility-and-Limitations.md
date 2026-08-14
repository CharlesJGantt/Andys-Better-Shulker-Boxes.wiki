# Compatibility and Limitations

## Supported Environments

- Minecraft Bedrock 1.21.120 or newer
- Windows, Android, iPhone, and iPad
- Xbox, PlayStation, and Nintendo Switch through supported Realm delivery
- Single-player and multiplayer worlds
- Realms and Bedrock servers that support world Behavior and Resource Packs
- Overworld, Nether, and End
- Standard graphics and Vibrant Visuals

## No Experimental Features Required

The add-on uses stable Bedrock Script APIs. It does not require Cheats, commands, Beta APIs, or experimental gameplay toggles.

Minecraft makes the final achievement-eligibility decision for every world. A world that previously enabled Creative mode, Cheats, Experiments, or an ineligible template may already have achievements disabled.

## Upward-Facing Labels Only

Labels currently render on the surface facing upward in the game world. They do not yet rotate onto the shulker's actual oriented lid face when the shulker is mounted on a wall or ceiling.

Use upright shulker boxes for this release. Oriented-lid placement is planned for a future update.

## Item Rendering

Bedrock does not expose a stable arbitrary `ItemStack` renderer to custom add-on entities. The add-on maps vanilla item IDs to their normal Mojang texture paths and displays the matching flat icon.

- The catalog covers a large set of current vanilla Bedrock item IDs.
- Every item has not been manually tested in-game.
- Items from other add-ons use the paper fallback until a compatible texture path is added.
- Enchantment glint is not reproduced.
- Durability-state visuals are not reproduced.

Report missing or incorrect icons with the exact item name, Minecraft version, device, and add-on version.

## Inventory Display Boundary

Labels appear only on shulker boxes placed in the world. The add-on does not alter portable shulker-box icons or add dynamic previews to normal inventory, chest, or hotbar interfaces.

Inventory tooltip previews and storage fill bars are not included in version 1.0.12.
