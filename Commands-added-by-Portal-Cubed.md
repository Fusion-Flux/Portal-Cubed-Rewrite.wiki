Portal Cubed has a handful of new commands to interact with its content and features, all of which are subcommands of `/portalcubed`.  This page serves to document them, their syntax, and how to use them.

# Fizzle

`/portalcubed fizzle` allows for using the various fizzler behaviors through commands, including disintegration, removing portals created by entities, and cleaning gel off of entities.  It requires operator permission to run.

### Format

`/portalcubed fizzle` has 3 additional subcommands - `disintegration`, `portal_clearing`, and `paint_clearing`.  Each of these takes an entity selector as a required argument.

* **`/portalcubed fizzle disintegration <targets>`** disintegrates the selected entities.  The command will succeed unless all selected entities are part of the `#portalcubed:immune_to_disintegration` entity type tag.

* **`/portalcubed fizzle portal_clearing <targets>`** removes any portals that were created by the selected entities.  The command will succeed as long as at least one selected entity has portals to be removed.

* **`/portalcubed fizzle paint_clearing <targets>`** removes any gel coating the selected entities.  For entities that become temporarily coated upon contact with gel blobs, such as players, it ends the effect early.  For entities that become permanently coated upon contact with gel blobs, such as cubes, it reverts them to an unpainted state.  The command will succeed as long as at least one selected entity has gel that can be cleared.

_Note: paint_clearing won't do anything until gels are added, but remains part of the command in preparation_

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

* **`/portalcubed create_construct x1 y1 z1 x2 y2 z2 <construct_name>`**

### Example
```
/portalcubed create_construct 10 56 127 24 72 157 house
```


# Portal

`/portalcubed portal` allows for manipulation of portals with commands, and has 3 additional subcommands - `create`, `modify`, and `remove`.  It requires operator permission to run.

### Format - Create

`/portalcubed portal create` allows you to spawn a portal through commands.  

* **`/portalcubed portal create`**
  * **`<key>`** - A string between 1 and 32 characters in length.  A primary and secondary portal with the same key will link.
    * **`<polarity>`** - Either `primary` or `secondary`.
      * **`<placement>`** - The position, rotation, and spawn method for creating the portal.  See the section below for more details.
        * **`<type>`** - Optional namespaced [portal type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#portal-types), defaults to `portalcubed:round`.
        * **`<color>`** - Optional hex color, defaults to the default color of the portal type being used.
        * **`no_rendering`** - Optional.  If present, disables the see-through rendering of the created portal.
        * **`no_validation`** - Optional.  If present, disables the placement validation of this portal, allowing it to be created in places that would not normally support a portal.

**Placement**

The 3 placement types are `place_on`, `place_at`, and `shot_from`.
* **`place_on`** takes a block position, a direction, and an optional y rotation value, OR a block position and quaternion.  Portals created with `place_on` are created on the block used in the command.  
* **`place_at`** takes a position, a direction, and an optional y rotation value, OR a position and quaternion.  Portals created with `place_at` are created at the exact position used in the command.
* **`shot_from`** takes a position and a direction, OR a position and a set of pitch and yaw rotations, OR a position and a quaternion.  Portals created with `shot_from` act as if a portal gun was fired from the position and rotation used in the command.

The command will succeed unless one of the following is true:
- A portal with the specified `key` and `polarity` already exists.
- The `type` used does not exist.
- The `key` is longer than 32 characters.
- The `rendering` argument is set to `true` for a `type` that doesn't support rendering.
- `shot_from` placement is used and the shot travels for more than 16 blocks.

### Examples - Create

```
/portalcubed portal create chamber23 primary place_on 10 43 98 west portalcubed:round #FF00FF no_rendering

/portalcubed portal create Chamber_12 secondary place_at 120.5 173.246 394 up 90 portalcubed:rectangle #00FFFF no_validation

/portalcubed portal create CHAMBER6 secondary shot_from 100 64 256 45 45 portalcubed:legacy_round no_rendering no_validation
```

### Format - Modify

`/portalcubed portal modify` allows you to modify a property of an existing portal with commands.

* **`/portalcubed portal modify`**
  * **`<key>`** - The key of the portal to modify.
    * **`<polarity>`** - The polarity of the portal to modify.
      * **`color`** - Subcommand to modify the portal's color.
        * **`<color>`** - The new color for the portal to use.
      * **`placement`** - Subcommand to modify the portal's placement method.  Used for changing position and rotation with one command.
        * **`<place_at|place_on|shot_from>`** - The new placement method for the portal to use.  See the **Placement** section of the `create` subcommand for more details.
      * **`position`** - Subcommand to modify the portal's location.
        * **`<position>`** - The new position of the portal.
      * **`render`** - Subcommand to modify if the portal has rendering.
        * **`<true | false>`** - The new state for if the portal renders.
      * **`rotation`** - Subcommand to modify the portal's rotation.
        * **`<rotation>`** - The new rotation of the portal.  Takes a direction and optional y rotation, OR a quaternion.
      * **`type`** - Subcommand to modify the portal's type.
        * **`<type>`** - The new type for the portal to use.
      * **`validate`** - Subcommand to modify if the portal validates its position.
        * **`<true | false>`** - The new state for if the portal validates.

The command will succeed unless one of the following is true:
- A portal with the specified `key` and/or `polarity` does not exist.
- The `type` to change to does not exist.
- The `render` argument is set to `true` for a `type` that doesn't support rendering.


### Examples - Modify

```
/portalcubed portal modify chamber6 primary type portalcubed:legacy_rectangle

/portalcubed portal modify gateway secondary color #00FFFF

/portalcubed portal modify gateway secondary placement shot_from ~ ~ ~ 45 45

/portalcubed portal modify CHAMBER17 primary render false

/portalcubed portal modify gerald primary position 106 75 26

/portalcubed portal modify chamber_2 primary rotation 1 1 1 1

/portalcubed portal modify Chamber18 primary rotation up 90

/portalcubed portal modify aaaAAAAaAaaa secondary validate false
```

### Format - Remove

`/portalcubed portal remove` allows for removal of portals with commands.

* **`/portalcubed portal remove`**
  * **`<key>`** - The key of the portal(s) to remove.
    * **`<polarity>`** - Optional, if excluded removes both portals of the selected key.
  * **`all`** - An alternative to specifying a specific key and/or polarity.  Removes all loaded portals from the world.

The command will succeed unless one of the following is true:
- Portal(s) with the specified `key` and/or `polarity` do not exist.
- No portals exist when using `remove all`.

### Examples - Remove

```
/portalcubed portal remove Chamber12 primary

/portalcubed portal remove all

/portalcubed portal remove chamber_7
```

# Client

`/portalcubed client` allows for players to configure client-side options.  It does not require any permissions to run, as it only affects the player that ran the command.

### Format

`/portalcubed client` currently has 3 subcommands tied to the different options - `portal_recursions`, `portal_rendering`, and `camera_smoothing_time`.  Similar to vanilla's `/gamerule` command, if you leave out the value following a subcommand, it displays a chat message with what the value is currently set to.

* **`/portalcubed client portal_recursions`** allows you to set how many recursions portal pairs have when rendering.  Accepted values are any integer from 1 to 16, though higher numbers can have a significant performance impact.  The default value is 5.

* **`/portalcubed client portal_rendering`** allows you to toggle portal view rendering entirely.  Accepted values are `enabled` and `disabled`.  The default value is `enabled`.

* **`/portalcubed client camera_smoothing_time`** allows you to change the speed that the camera rotates when moving through portals with conflicting orientation, in milliseconds.  Accepted values are any integer from 0 to 1000.  The default value is 250. (todo, this value is a placeholder guess)

### Examples

```
/portalcubed client portal_recursions 3

/portalcubed client portal_rendering

/portalcubed client camera_smoothing_time 250
```

