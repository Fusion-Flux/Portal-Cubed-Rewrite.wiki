Portal Cubed has a handful of new commands to interact with its content and features, all of which are subcommands of `/portalcubed`.  This page serves to document them, their syntax, and how to use them.

# Fizzle

`/portalcubed fizzle` allows for using the various fizzler behaviors through commands, including disintegration, removing portals created by entities, and cleaning gel off of entities.  It requires operator permission to run.

### Format

`/portalcubed fizzle` has 3 additional subcommands - `disintegration`, `portal_clearing`, and `paint_clearing`.  Each of these takes an entity selector as a required argument.

* **`/portalcubed fizzle disintegration <targets>`** disintegrates the selected entities.  The command will succeed unless all selected entities are part of the `#portalcubed:immune_to_disintegration` entity type tag.

* **`/portalcubed fizzle portal_clearing <targets>`** removes any portals associated with the selected entities.  The command will succeed as long as at least one selected entity has portals to be removed.

* **`/portalcubed fizzle paint_clearing <targets>`** removes any gel coating the selected entities.  For entities that become temporarily coated upon contact with gel blobs, such as players, it ends the effect early.  For entities that become permanently coated upon contact with gel blobs, such as cubes, it reverts them to an unpainted state.  The command will succeed as long as at least one selected entity has gel that can be cleared.

_Note: `portal_clearing` and `paint_clearing` are unimplemented as of Alpha 2.  The Portal Association System is not implemented, and neither are gels._

### Examples
```
/portalcubed fizzle disintegration @e[type=!player,distance=..5]

/portalcubed fizzle portal_clearing @a

/portalcubed fizzle paint_clearing @e[type=companion_cube]
``` 

# Create Construct

`/portalcubed create_construct` is used in combination with the [`construct_set` data type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#construct-sets).  If you are trying to add more constructs through a datapack, be sure to read that section of the Data Driven Content page.  It requires operator permission to run.

### Format

`/portalcubed create_construct` has 3 additional arguments - a start location, an end location, and the name of the construct.  When the command is run, a file with the construct data is created at `generated/minecraft/constructs` in your world's folder.

* **`/portalcubed create_construct <x1> <y1> <z1> <x2> <y2> <z2> <construct_name>`**

### Example
```
/portalcubed create_construct 10 56 127 24 72 157 house
```


# Portal

`/portalcubed portal` allows for manipulation of portals with commands, and has 3 additional subcommands - `create`, `modify`, and `remove`.  It requires operator permission to run.

### Format - Create

`/portalcubed portal create` allows you to spawn a portal through commands.  

* **`/portalcubed portal create <key> <polarity> <type> <placement>`**
  * **`<key>`** - A string up to 64 characters in length.  A primary and secondary portal with the same key will link.
  * **`<polarity>`** - Either `primary` or `secondary`.
  * **`<type>`** - A namespaced [portal type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#portal-types).  Additional properties of portals, such as color, are specified using an item component-like format.  See the `Portal Components` section below for more details.
  * **`<placement>`** - The position, rotation, and spawn method for creating the portal.  See the `Placement` section below for more details.

**Portal Components**

Portal components are optional additional data for portals.  There are currently 4 types:
* **`color`**: This is being reworked again, so if this doesn't get updated when that happens yell at me (carter)
* **`no_rendering`**: If present, the portal cannot be seen through.  Has no fields.  Does nothing on portal types that don't use see-through rendering by default.
* **`no_tracer`**: If present, the portal does not show a tracer when obscured by solid objects.  Has no fields.  
* **`validator`**: Controls which surface validator the portal uses.  Has the following fields:
  * **`type`**: Which validator to use.  Currently, either `portalcubed:standard` or `portalcubed:none`.
  * **`rotation`**: The starting rotation of the portal to check when validating.  Required if the `portalcubed:standard` type is used.

**Placement**

The 3 placement types are `place_on`, `place_at`, and `shot_from`.
* **`place_on`** takes a block position, a direction, and an optional y rotation value, OR a block position and quaternion.  Portals created with `place_on` are created on the block used in the command.  
* **`place_at`** takes a position, a direction, and an optional y rotation value, OR a position and quaternion.  Portals created with `place_at` are created at the exact position used in the command.
* **`shot_from`** take can take a position and direction, a position and set of pitch/yaw rotations, a position and quaternion, or an entity to shoot from.  Portals created with `shot_from` act as if a portal gun was fired from the position and rotation used in the command.  If an entity is used as the origin of the shot, the `eyes` position of the entity is used instead of `feet`.

The command will succeed unless one of the following is true:
- A portal with the specified `key` and `polarity` already exists.
- The `type` used does not exist.
- The `key` is longer than 64 characters.
- `shot_from` placement is used and the shot travels for more than the [`portalShotRangeLimit` gamerule](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Gamerules-added-by-Portal-Cubed) is set to.

### Examples - Create

```
/portalcubed portal create chamber23 primary portalcubed:round[color="#FF00FF",no_rendering={}] place_on 10 43 98 west

/portalcubed portal create Chamber_12 secondary portalcubed:rectangle[color={type:"jeb",color_offset:8},validator={type:"standard",rotation:0}] place_at 120.5 173.246 394 up 90

/portalcubed portal create CHAMBER6 secondary portalcubed:legacy_round[no_rendering={},no_tracer={}] shot_from 100 64 256 45 45 
```

### Format - Modify

`/portalcubed portal modify` allows you to modify a property of an existing portal with commands.

* **`/portalcubed portal modify <key> <polarity> ...`**
  * **`... color <color_type> <color|offset>`** - Subcommand to modify the portal's color.  
  * **`... placement <place_at|place_on|shot_from>`** - Subcommand to modify the portal's placement method.  Used for changing position and rotation with one command.  See the **Placement** section of the `create` subcommand for more details.
  * **`... position <position>`** - Subcommand to modify the portal's location.
  * **`... render <true|false>`** - Subcommand to modify if the portal has rendering.
  * **`... tracer <true|false>`** - Subcommand to modify if the portal shows a tracer.
  * **`... rotation <rotation>`** - Subcommand to modify the portal's rotation.  Takes a direction and optional y rotation, OR a quaternion.
  * **`... type <type>`** - Subcommand to modify the portal's type.
  * **`... validator <validator>`** - Subcommand to modify how the portal validates the surface it is placed on.

The command will succeed unless one of the following is true:
- A portal with the specified `key` and/or `polarity` does not exist.
- The `type` to change to does not exist.
- The `render` argument is set to `true` for a `type` that doesn't support rendering.


### Examples - Modify

```
/portalcubed portal modify chamber6 primary type portalcubed:legacy_rectangle

/portalcubed portal modify gateway secondary color constant #00FFFF

/portalcubed portal modify gateway secondary placement shot_from ~ ~ ~ 45 45

/portalcubed portal modify CHAMBER17 primary render false

/portalcubed portal modify Alpha2Tomorrow primary tracer false

/portalcubed portal modify gerald primary position 106 75 26

/portalcubed portal modify chamber_2 primary rotation 1 1 1 1

/portalcubed portal modify Chamber18 primary rotation up 90

/portalcubed portal modify aaaAAAAaAaaa secondary validator portalcubed:none
```

### Format - Remove

`/portalcubed portal remove` allows for removal of portals with commands.

* **`/portalcubed portal remove ...`**
  * **`... <key> ...`** - The key of the portal(s) to remove.
    * **`... <polarity>`** - Optional, if excluded removes both portals of the selected key.
  * **`... all`** - An alternative to specifying a specific key and/or polarity.  Removes all loaded portals from the world.

The command will succeed unless one of the following is true:
- Portal(s) with the specified `key` and/or `polarity` do not exist.
- No portals exist when using `remove all`.

### Examples - Remove

```
/portalcubed portal remove Chamber12 primary

/portalcubed portal remove all

/portalcubed portal remove chamber_7
```

# Data Get|Merge|Modify|Remove Portalcubed:portal

`/data` has been expanded to allow checking and modifying the data of portals, as an alternative to using `/portalcubed portal`.  

### Format

Using the data command to interact with portals works nearly the same as using it to interact with blocks, entities, etc.

* **`/data ...`** 
  * **`... get portalcubed:portal <key> <polarity> <target> <scale>`**
  * **`... merge portalcubed:portal <key> <polarity> <nbt>`**
  * **`... modify portalcubed:portal <key> <polarity> <target> <append|insert|merge|prepend|set> ...`**
  * **`... remove portalcubed:portal <key> <polarity> <target>`**

The `portalcubed:portal` argument for `/data` takes the following arguments to identify the portal you are trying to modify:
* **`<key>`** - The Pair ID of the portal to target.
* **`<polarity>`** - The Polarity of the portal to target.

All other arguments of the command function identically to using `/data` on vanilla sources.  See the [Minecraft Wiki](https://minecraft.wiki/w/Commands/data) for additional information on how to use `/data`.

### Examples

```
/data get portalcubed:portal Gerald primary validator

/data merge portalcubed:portal Chamber10 primary {color:172697}

/data modify portalcubed:portal Player427 primary origin set from entity @s Pos
```

# Client

`/portalcubed_client config` allows for players to configure client-side options.  It does not require any permissions to run, as it only affects the player that ran the command.

### Format

`/portalcubed_client config` currently has 2 subcommands tied to the different options, and a `reset` argument that sets all config values back to their initial values.  The two subcommand options are `portal_rendering_levels` and `camera_smoothing_time`.  Similar to vanilla's `/gamerule` command, if you leave out the value following a subcommand, it displays a chat message with what the value is currently set to.

* **`/portalcubed_client config portal_rendering_levels`** allows you to set how many view recursions portal pairs have when rendering, including the initial view.  Accepted values are any integer from 0 to 8, though **higher numbers will have a significant performance impact, and may make your game unplayable**.  Setting portal rendering levels to 0 disables seeing through portals entirely.  The default value is 3.

* **`/portalcubed_client config camera_smoothing_time`** allows you to change the speed that the camera rotates when moving through portals with conflicting orientation, in milliseconds.  Accepted values are any integer from 0 to 1000.  The default value is 250. (todo, this value is a placeholder guess)

### Examples

```
/portalcubed_client config portal_rendering_levels 2

/portalcubed_client config camera_smoothing_time 250

/portalcubed_client config reset
```

