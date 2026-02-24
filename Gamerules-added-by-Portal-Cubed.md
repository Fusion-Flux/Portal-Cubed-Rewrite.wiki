Portal Cubed uses a handful of gamerules to allow for the customization of certain behaviors.  This page documents those gamerules and what behaviors are tied to them.  These descriptions can also be found ingame by accessing the gamerules list in the Create World screen.

| Rule Name | Description | Default Value | Type |
| :-------- | :------- |  :------- |   :------- | 
| `propSnatching` | Controls whether or not props being held by a player are able to be grabbed by other players without being dropped first. | true | Boolean |
| `toxicGooSourceConversion` | When flowing toxic goo is surrounded on two sides by toxic goo sources it converts into a source. | true | Boolean |
| `toxicGooDamage` | Damage (per second) toxic goo deals to entities touching it. | 10 | Integer |
| `portalPositionSnapping` | Controls the position alignment of portals to blocks, in fractions of a full block (1/n).  Must be between 1 and 32. | 32 | Integer |
| `portalRotationSnapping` | Controls the rotation alignment of portals placed on floors and ceilings, in degrees.  Must be between 0 and 90, where 0 allows free rotation and 90 aligns portals with blocks. | 0 | Integer |
| `allowRotatedWallPortals` | Allows portals on walls to be placed sideways when there is not enough sufficient space to place it upright. | false | Boolean |
| `portalShotRangeLimit` | The range limit of portal shots, in blocks.  Must be between 1 and 512. | 512 | Integer |
| `portalsVanishOnDeath` | Whether player-placed portals vanish when that player dies. | true | Boolean |
| `restrictValidPortalSurfaces` | Changes the list of valid portal surface blocks from a blacklist [(#portalcubed:cant_place_portal_on)](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Tags-added-by-Portal-Cubed#block-tags) to a whitelist [(#portalcubed:unrestricted_portal_surfaces)](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Tags-added-by-Portal-Cubed#block-tags). Intended for use in custom maps. | false | Boolean |
| `portalsBumpThroughWalls` | Controls whether or not portal bumping can be used to bypass thin walls, such as glass panes. Intended for use in custom maps. | true | Boolean |
| `allowShootingPortalsThroughPortals` | Allows Portal shots to pass through existing Portal pairs. | false | Boolean |
| `manualPortalClearing` | Controls whether or not players can clear the portals of held portal guns using a keybind. Intended for use in custom maps. | true | Boolean |
| `portalValidation` | Controls whether or not there are placement checks when shooting portals. Intended mainly as a debug option and is likely to cause unexpected behavior - please do not report issues about portals placed without validation. | true | Boolean |
