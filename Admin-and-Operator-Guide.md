# Admin and Operator Guide

## In-game operator menu

Version 1.1.7 has no tunable behavior categories and therefore does not expose an operator form. The complete feature is controlled at the world level by activating or deactivating **Andy's Better Shulker Boxes BP** and its linked Resource Pack. Ordinary label use does not require operator permission.

World owners should keep both packs at matching versions, back up established worlds before updating, and verify one label removal plus one pickup-and-replacement cycle after an update.

## Dedicated Server / console support

Install both packs on the server world and require the Resource Pack for joining players. No `scriptevent` commands are exposed in 1.1.7 because there are no configurable values to set, list, reset, or query.

Useful server checks:

1. Confirm the BP and RP versions both show 1.1.7.
2. Confirm players receive the Resource Pack.
3. Test labels in each enabled dimension.
4. Review the Content Log for messages beginning with `shulkerlabels` if recovery is deferred.

## Fail-closed behavior

If label storage, recovery, or pickup association cannot complete safely, the add-on keeps the authoritative stored item and defers the operation. It does not deliberately reconstruct a valuable label from only an item identifier or discard stored data. A warning or action-bar message may ask the player to retry after the relevant chunk, inventory, or drop becomes available.

## Companion add-on integration

Version 1.1.7 has no required companion add-ons and no special integration contract. Other packs that replace shulker rendering, alter block interaction, or implement unusual automated block breaking may conflict. Test those combinations in a backed-up staging world.
