Portal Cubed uses a handful of gamerules to allow for the customization of certain behaviors.  This page documents those gamerules and what behaviors are tied to them.  These descriptions can also be found ingame by accessing the gamerules list in the Create World screen.

| Rule Name | Description | Default Value | Type |
| :-------- | :------- |  :------- |   :------- | 
| `prop_snatching` | Controls whether or not props being held by a player are able to be grabbed by other players without being dropped first. | true | Boolean |
| `toxic_goo_source_conversion` | When flowing toxic goo is surrounded on two sides by toxic goo sources it converts into a source. | true | Boolean |
| `toxic_goo_damage` | Damage (per second) toxic goo deals to entities touching it. | 10 | Integer |
| `portal_shot_range_limit` | The range limit of portal shots, in blocks.  Must be between 1 and 512. | 512 | Integer |
| `allow_rotated_wall_portals` | Allows portals on walls to be placed sideways when there is not enough space to place it upright. | false | Boolean |
| `portals_vanish_on_death` | Whether player-placed portals vanish when that player dies. | true | Boolean |
| `restrict_valid_portal_surfaces` | Changes the list of valid portal surface blocks from a blacklist [(#portalcubed:cant_place_portal_on)](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Tags-added-by-Portal-Cubed#block-tags) to a whitelist [(#portalcubed:unrestricted_portal_surfaces)](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Tags-added-by-Portal-Cubed#block-tags). Intended for use in custom maps. | false | Boolean |
| `portals_bump_through_walls` | Controls whether or not portal bumping can be used to bypass thin walls, such as glass panes. Intended for use in custom maps. | true | Boolean |
| `allow_shooting_portals_through_portals` | Allows Portal shots to pass through existing Portal pairs. | false | Boolean |
| `manual_portal_clearing` | Controls whether or not players can clear the portals of held portal guns using a keybind. Intended for use in custom maps. | true | Boolean |