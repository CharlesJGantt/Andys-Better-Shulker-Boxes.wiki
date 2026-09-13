# Compatibility and Troubleshooting

## Compatibility

- Minecraft Bedrock 1.21.120 or newer
- Matching Behavior and Resource Packs required
- Windows, Android, iPhone, and iPad; consoles through Realm delivery
- Single-player, multiplayer, Realms, and compatible Bedrock servers
- Overworld, Nether, and End
- Standard graphics and Vibrant Visuals/PBR
- No cheats, Beta APIs, experiments, commands, or dependencies required

Labels appear only on shulkers placed in the world. The add-on does not change portable shulker icons in inventories, chests, or the hotbar. Unsupported items from other add-ons use the paper icon. Enchantment glint and durability-state artwork are not reproduced on the flat display, although that item data is preserved.

![A wide view of labels placed on several shulker-box side faces](https://raw.githubusercontent.com/CharlesJGantt/Andys-Better-Shulker-Boxes/main/images/side-labels-wide.jpg)

## Troubleshooting

### A label was applied but is invisible

- Confirm both packs are active at version 1.1.7.
- Completely leave and reopen the world after changing packs.
- Remove obsolete pack copies under **Minecraft Settings → Storage**.
- Test once with other shulker-changing or PBR packs disabled.

### The wrong icon appears or the label looks like paper

- Confirm the label is a vanilla Minecraft item.
- Reapply it after confirming both packs are current.
- Report the exact item name with a screenshot.

### Sneak-interacting does not apply or remove a label

- Hold a real item to apply or replace a label.
- Select an empty hotbar slot to remove one.
- Continue sneaking while interacting directly with the shulker or visible icon.
- Confirm the Behavior Pack is active.

### A label did not restore after moving the shulker

- Confirm that exact shulker item came from mining the labeled box.
- Place it normally rather than using an automated block-breaking system.
- Retain the affected shulker item and capture the first `shulkerlabels` Content Log message.

### The item dropped instead of entering the inventory

The inventory could not accept the item. Pick up the nearby drop promptly; normal Minecraft despawn and environmental-damage rules apply after recovery creates a world item.

### Vibrant Visuals looks wrong

- Confirm the matching Resource Pack is active.
- Remove older pack copies and restart Minecraft.
- Test with other PBR or shulker-changing packs disabled.

## Reporting problems

Include the add-on version, exact Minecraft version and platform, graphics mode, world type, active pack order, item used and its relevant data, shulker orientation, clicked face, reproduction steps, screenshots or video, and relevant Content Log entries. State whether the issue repeats in a new backed-up test world with other add-ons disabled.
