Portal Cubed uses a handful of gamerules to allow for the customization of certain behaviors.  This page documents those gamerules and what behaviors are tied to them.  These descriptions can also be found ingame by accessing the gamerules list in the Create World screen.

| Rule Name | Description | Default Value | Type |
| :-------- | :------- |  :------- |   :------- | 
| `propSnatching` | Controls whether or not props being held by a player are able to be grabbed by other players without being dropped first. | true | Boolean |
| `toxicGooSourceConversion` | When flowing toxic goo is surrounded on two sides by toxic goo sources it converts into a source. | true | Boolean |
| `toxicGooDamage` | Damage (per second) toxic goo deals to entities touching it. | 10 | Integer |
| `portalPositionSnapping` | Controls the position alignment of portals to blocks, in fractions of a full block (1/n).  Must be between 1 and 32. | 32 | Integer |
| `portalRotationSnapping` | Controls the rotation alignment of portals placed on floors and ceilings, in degrees.  Setting to 90 aligns portals with blocks, and setting to 0 disables rotation snapping entirely. | 0 | Integer |
| `allowRotatedWallPortals` | Controls whether or not wall portals are allowed to be placed sideways in valid horizontal 1x2 positions.  If a surface has room for both a vertical and horizontal portal, vertical will take priority. | false | Boolean |
| `portalShotRangeLimit` | The range limit of portal shots, in blocks. | 512 | Integer |
| `portalsVanishOnDeath` | Whether player-placed portals vanish when that player dies. | true | Boolean |
| `restrictValidPortalSurfaces` | Changes the list of valid portal surface blocks from a blacklist [(#portalcubed:cant_place_portal_on)](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Tags-added-by-Portal-Cubed#block-tags) to a whitelist [(#portalcubed:unrestricted_portal_surfaces)](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Tags-added-by-Portal-Cubed#block-tags). Intended for use in custom maps. | false | Boolean |
| `portalsBumpThroughWalls` | Controls whether or not portal bumping can be used to bypass thin walls, such as glass panes. Intended for use in custom maps.  **Currently disabled due to introducing a large number of issues, but will be readded after Alpha 2.** | true | Boolean |
| `disableManualPortalClearing` | Disables the ability for players to clear their portals with a keybind. Intended for use in custom maps. | false | Boolean |
| `disablePortalValidation` | Disables placement checks when shooting portals, allowing them to be placed on any surface including overhangs. Intended mainly as a debug option and is likely to cause unexpected behavior - please do not report issues about portals placed without validation. | false | Boolean |
