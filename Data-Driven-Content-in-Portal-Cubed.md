Many of Portal Cubed's features are data driven, allowing for expansion through datapacks.  Such features include Signage, Construct Sets, Portal Types, Portal Gun Skins, and Portal Gun Crosshairs.  This page documents the formats for these features, and provides examples to aid in their creation.

# Signage
Signage are images that are selectable in the `Large Signage`, `Small Signage`, `Aged Large Signage`, and/or `Aged Small Signage` blocks.  They serve as decoration and indicators for test chambers.
### Format
Signage images are controlled by files at `data/namespace/portalcubed`.  There are two subfolders, `small_signage` and `large_signage`, for the respective sign sizes.  Signage are sorted alphabetically by filename, and are structured according to the following format:
  * **`clean_texture`**: Optional.  A namespaced texture path starting after the `textures` folder.
  * **`aged_texture`**: Optional.  A namespaced texture path starting after the `textures` folder.
  * **`name`**: A JSON text component for the name of the signage.

_Note: Both `clean_texture` and `aged_texture` are optional, but at least one must be present.  **Signage textures must be on both the block/item atlas and GUI atlas to work properly** - if you place your signage texture at `namespace/textures/signage`, it will be added to both automatically.  If you want your signage to be emissive, see the page on [emissives.json](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Using-Emissives.json) for how to do that._
### Example 
```
{
  "clean_texture": "portalcubed:signage/large_signage_blank",
  "aged_texture": "portalcubed:signage/aged_large_signage_blank",
  "name": {
    "translate": "signage.portalcubed.large_signage.blank"
  }
}
```
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/data/portalcubed/portalcubed

# Construct Sets
Constructs are structures placed by the Construction Cannon.  Construct Sets control how one or more constructs are placed by the cannon.
### Format
The structures placed by the Construction Cannon are controlled by files at `data/namespace/construct_set`.  Construct sets are structured according to the following format:

  * **`material`**: An item tag for materials that will be accepted as payment to place this construct.  All constructs that use this tag will be grouped together.
  * **`type`**: The type of construct to be placed.  Possible values are `single` and `pillar`.  `single` is used for constructs that cannot be rotated, and is always placed the same.  `pillar` is used for constructs that can be rotated.

When `type` is `single`:
  * **`construct`**: The construct that is placed.  Refer to the note at the end of this section on how to get this part of the file from an ingame structure.
  * **`cost`**: Optional, defaults to the number of blocks in the construct.  Allows you to override the amount of materials consumed when placing the construct.  

When `type` is `pillar`:
  * **`chooser`**: Determines how the construct is placed.  Possible values are `clicked_face` (acts like logs) and `player_facing` (acts like pistons).
  * **`preview`**: Optional, defaults to `vertical`.  Determines how the construct will display in the construction cannon GUI.  Possible values are `horizontal` and `vertical`, with each using the associated construct defined below.
  * **`vertical`**: The construct that is placed in the `vertical` orientation.  Refer to the note at the end of this section on how to get this part of the file from an ingame structure.
  * **`horizontal`**: The construct that is placed in the `horizontal` orientation.  Refer to the note at the end of this section on how to get this part of the file from an ingame structure.
  * **`cost`**: Required if the number of blocks in the `horizontal` and `vertical` constructs differ, otherwise optional.  Allows you to override the amount of materials consumed when placing the construct.  

*Note: Exporting a construct - With your construct built ingame, run the following command: `/portalcubed create_construct x1 y1 z1 x2 y2 z2 <construct name>`.  This will create a file of the same name at `generated/minecraft/constructs` in your world's folder.  Use the contents of this file as the value for the `construct`, `vertical`, and/or `horizontal` fields.*
### Examples
```
{
  "material": "#portalcubed:aged_padded_gray_panel_materials",
  "type": "single",
  "construct": {
     "0,0,0": "portalcubed:aged_padded_gray_half_panel"
  }
}
```
```
{
  "material": "#portalcubed:crossbar_materials",
  "type": "pillar",
  "chooser": "clicked_face",
  "vertical": {
    "0,0,0": {
      "Properties": {
        "axis": "y"
      },
      "Name": "portalcubed:crossbar_pillar"
    }
  },
  "horizontal": {
    "0,0,0": {
      "Properties": {
        "axis": "x"
      },
      "Name": "portalcubed:crossbar_pillar"
    }
  }
}
```
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/data/portalcubed/construct_set

# Portal Types
Portal Types are cosmetic skins for portals.

### Format
Portal types are controlled by files at `data/namespace/portal_type`, and are structured according to the following format:

  * **`name`**: A JSON text component for the name of the portal.
  * **`default_primary_color`**: A hex color code for the default primary color of this portal type.
  * **`default_secondary_color`**: A hex color code for the default secondary color of this portal type.
  * **`weight`**: Optional.  An integer weight value for manually controlling the order that portal types are listed in the portal gun customization menu.  Higher values are weighted to the bottom of the list, and portal types without a listed weight are placed at the end of the list.  If two portal types have the same weight, they are sorted alphabetically by filename.
  * **`group`**: Optional.  A string identifier.  If two portal types share a group, they become part of a collapsible group in the portal gun customization GUI.  For portals in a group, the lowest weight of a portal in the group determines where that group is placed in the list.
  * **`locked`**: Optional, defaults to `false`.  A boolean to control whether or not this portal type is locked by default.  Portal types can be assigned as a reward for earning advancements, much like recipes and experience points.
  * **`sounds`**: Optional.  Lists of sounds the portal type uses.  See the section below for more details.
  * **`textures`**: Lists of textures the portal type uses.  See the section below for more details.
  * **`stencil`**: Optional.  A namespaced texture path starting after the `textures` folder.  If present, will make the portal see-through when open, in the shape of the stencil.
  * **`place_animation`**: Optional, defaults to `expand_all_center`.  Controls the animation that plays when the portal is placed.  See the section below for more details.

**Sounds**

There are three categories for sounds - `shared`, `primary`, and `secondary`.  Sounds defined in `shared` are used for both the primary and secondary portal.  Sounds defined in `primary` or `secondary` are used for that respective portal polarity.  All three categories are optional and can be mixed, though if a sound is defined in both `shared` and a specific polarity, the polarity will take priority.  

* **`sounds`**
  * **`shared` | `primary` | `secondary`** 
    * **`open`**: Optional, plays no sound if excluded.  A sound event.  Plays when the portal opens.
    * **`close`**: Optional, plays no sound if excluded.  A sound event.  Plays when the portal closes.
    * **`travel`**: Optional, plays no sound if excluded.  A sound event.  Plays when something travels through the portal. 

todo - finalize these sound types.  probably going to be `open` `close` `fizzle` `enter` and `exit`, maybe `idle` as well.

**Textures**

Portal types have three texture types: `open`, `closed`, and `tracer`.  `open` and `closed` are used depending on whether or not the portal is able to be traveled through.  `tracer` is used when the portal is obstructed to help track its position through walls or other opaque objects.  There are two ways to define the textures used for these types - a single texture path, or a set of layers.  When using layers, you can additionally specify whether or not to tint each layer individually.

When using a single texture path:
* **`textures`**
  * **`open` | `closed` | `tracer`**: A namespaced texture path starting after the `textures` folder.  This texture is tinted by default.

When using layers:
* **`textures`**
  * **`open` | `closed` | `tracer`**
    * **`base`**:  A namespaced texture path starting after the `textures` folder.  This texture is tinted by default.
    * **`overlay`**:  A namespaced texture path starting after the `textures` folder.  This texture is not tinted by default.

-or-

* **`textures`**
  * **`open` | `closed` | `tracer`**
    * **`base`**
      * **`texture`**: A namespaced texture path starting after the `textures` folder.
      * **`tint`**: Optional, defaults to `true`. A boolean that determines whether or not this layer is tinted.
    * **`overlay`**
      * **`texture`**: A namespaced texture path starting after the `textures` folder.
      * **`tint`**: Optional, defaults to `false`. A boolean that determines whether or not this layer is tinted.

_Note: The `base` layer is flush with the `stencil` if one is present, while the `overlay` is offset to be slightly above it.  Because of this, overlays appear in front of the base and stencil, but the base will z-fight with it if there's any overlap between the textures.  When using a single texture path, the entire texture is treated as a `base` and is flush with the stencil._

**Place Animation**

When shooting a portal, the animation that plays when the portal is placed on a surface can be customized.  The animation, optionally with an easing function to use, can be set in the `place_animation` field of the portal type file.

* **`place_animation`**: One of the listed place animations in the section below.

-or-

* **`place_animation`**
  * **`type`**: One of the listed place animations in the section below.
  * **`easing`**: An easing type.  See https://easings.net/ for examples.  Note that the `easing` must be written in snake_case, as opposed to the site's camelCase listings.

The possible animation types are:
- `pop_in` - The portal appears as soon as it is placed with no animation.
- `expand_all_center` - The portal expands both vertically and horizontally from the center until it reaches the correct size.
- `expand_vertical_top`, `expand_vertical_center`, `expand_vertical_bottom` - The portal expands vertically until it reaches the correct size, starting from the direction specified.
- `expand_horizontal_left`, `expand_horizontal_center`, `expand_horizontal_right` - The portal expands horizontally until it reaches the correct size, starting from the direction specified.
- `rotate_left`, `rotate_right` - The portal expands both vertically and horizontally from the center, while also rotating in the listed direction until it reaches the correct size and orientation.

### Examples
```
{
  "name": {
    "translate": "portal_type.portalcubed.round"
  },
  "default_primary_color": "0071E2",
  "default_secondary_color": "DB6D04",
  "weight": 0,
  "sounds": {
    "primary": {
      "open": "portalcubed:portal_type.portal_2.primary_open",
      "close": "portalcubed:portal_type.portal_2.primary_close",
      "travel": "portalcubed:portal_type.portal_2.primary_travel"
    },
    "secondary": {
      "open": "portalcubed:portal_type.portal_2.secondary_open",
      "close": "portalcubed:portal_type.portal_2.secondary_close",
      "travel": "portalcubed:portal_type.portal_2.secondary_travel"
    }
  },
  "textures": {
    "open": "portalcubed:portals/round/round_open",
    "closed": "portalcubed:portals/round/round_closed",
    "tracer": "portalcubed:portals/round/round_tracer"
  },
  "stencil": "portalcubed:portals/round/round_stencil"
}
```
```
{
  "name": {
    "translate": "block.minecraft.nether_portal"
  },
  "default_primary_color": "7417D2",
  "default_secondary_color": "7417D2",
  "weight": 70,
  "group": "dimension_portals",
  "locked": true,
  "sounds": {
    "shared": {
      "open": "minecraft:item.flintandsteel.use",
      "close": "minecraft:block.glass.break",
      "travel": "minecraft:block.portal.travel"
    }
  },
  "textures": {
    "open": {
      "base": {
        "texture": "portalcubed:portals/nether_portal/nether_portal_frame",
        "tint": false
      },
      "overlay": {
        "texture": "portalcubed:portals/nether_portal/nether_portal_open",
        "tint": true
      }
    },
    "closed": "portalcubed:portals/nether_portal/nether_portal_frame",
    "tracer": {
      "base": "portalcubed:portals/nether_portal/nether_portal_tracer",
      "overlay": "portalcubed:portals/nether_portal/nether_portal_tracer_overlay"
    }
  },
  "stencil": "portalcubed:portals/nether_portal/nether_portal_stencil"
}
```
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/data/portalcubed/portal_type (note: this doesn't exist yet)

# Portal Gun Crosshairs

While technically not *data* driven, Portal Gun Crosshairs can also be added and customized.  Rather than being controlled by the data pack, these can be created and changed with only a resource pack.

### Format
Portal gun crosshairs are controlled by files at `assets/namespace/portal_gun_crosshair_type`, and are structured according to the following format:

* **`name`**: A JSON text component for the name of the crosshair.
* **`remove_vanilla_crosshair`**: Optional, defaults to `false`. A boolean that controls whether or not the vanilla crosshair is hidden when holding a portal gun that uses this crosshair. 
* **`base`**: Optional.  A namespaced texture path starting after the `textures` folder.  This texture is always present while holding a portal gun that uses this crosshair, and is not tinted.
* **`primary`**
  * **`empty`**: A namespaced texture path starting after the `textures` folder.  This texture is used when the primary portal is not currently placed, and is tinted to the match the color of the primary portal.
  * **`placed`**: A namespaced texture path starting after the `textures` folder.  This texture is used when the primary portal is currently placed, and is tinted to the match the color of the primary portal.
  * **`last_placed`**: Optional. A namespaced texture path starting after the `textures` folder.  This texture is used when the primary portal was the last portal to be placed, and is tinted to the match the color of the primary portal.
* **`secondary`**
  * **`empty`**: A namespaced texture path starting after the `textures` folder.  This texture is used when the secondary portal is not currently placed, and is tinted to the match the color of the secondary portal.
  * **`placed`**: A namespaced texture path starting after the `textures` folder.  This texture is used when the secondary portal is currently placed, and is tinted to the match the color of the secondary portal.
  * **`last_placed`**: Optional. A namespaced texture path starting after the `textures` folder.  This texture is used when the secondary portal was the last portal to be placed, and is tinted to the match the color of the secondary portal.


### Examples
```
{
  "name": {
    "translate": "portal_gun_crosshair.portalcubed.round"
  },
  "remove_vanilla_crosshair": true,
  "base": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_base",
  "primary": {
      "empty": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_left",
      "placed": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_left_placed",
      "last_placed": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_left_last_placed"
  },
  "secondary": {
      "empty": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_right",
      "placed": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_right_placed",
      "last_placed": "portalcubed:gui/sprites/portal_gun_crosshair/round/round_right_last_placed"
  }
}
```
```
{
  "name": {
    "translate": "portal_gun_crosshair.portalcubed.beta"
  },
  "primary": {
      "empty": "portalcubed:gui/sprites/portal_gun_crosshair/beta/beta_left",
      "placed": "portalcubed:gui/sprites/portal_gun_crosshair/beta/beta_left_placed"
  },
  "secondary": {
      "empty": "portalcubed:gui/sprites/portal_gun_crosshair/beta/beta_right",
      "placed": "portalcubed:gui/sprites/portal_gun_crosshair/beta/beta_right_placed"
  }
}
```

More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/assets/portalcubed/portal_gun_crosshair_types

# Portal Gun Skins

Just like Portal Gun Crosshairs, Portal Gun Skins can be added via resource pack.  Portal Gun Skins control the appearance and sounds of a portal gun.

### Format

Portal Gun Skins are controlled by files at `assets/namespace/portal_gun_skins`, and are structured according to the following format:

* **`name`**: A JSON text component for the name of the crosshair.
* **`item model`**: A namespaced path to an item model definition, as would be used in the `minecraft:item_model` component
* **`weight`**: Optional.  An integer weight value for manually controlling the order that portal gun skins are listed in the portal gun customization menu.  Higher values are weighted to the bottom of the list, and skins without a listed weight are placed at the end of the list.  If two skins have the same weight, they are sorted alphabetically by filename.
* **`locked`**: Optional, defaults to `false`.  A boolean to control whether or not this portal gun skin is locked by default.  Portal gun skins can be assigned as a reward for earning advancements, much like recipes and experience points.
* **`sounds`**
  * **`primary_shoot`**: Optional.  The sound event to play when this portal gun skin fires a primary portal.
  * **`secondary_shoot`**: Optional.  The sound event to play when this portal gun skin fires a secondary portal.
  * **`fizzle`**: Optional.  The sound event to play when this portal gun skin has its portals reset.
  * **`release`**: Optional.  The sound event to play when this portal gun skin releases a held object.
  * **`hold_loop`**: Optional.  A sound event that is looped while this portal gun holds an object
  * **`cannot_grab`**: Optional.  The sound event to play when this portal gun skin attempts to grab something, but cannot.
  * **`grab`**
    * **`sound`**: Optional.  The sound event to play when this portal gun skin successfully grabs an object.
    * **`length`**: The length of the above sound, in ticks.  Required if a grab sound is present.


### Examples
```
{
  "name": {
    "translate": "portal_gun_skin.portalcubed.portal_gun"
  },
  "item": "portalcubed:items/portal_guns/portal_gun",
  "weight": 0,
  "sounds": {
    "primary_shoot": "portalcubed:portal_gun.default.primary_shoot",
    "secondary_shoot": "portalcubed:portal_gun.default.secondary_shoot",
    "fizzle": "portalcubed:portal_gun.default.fizzle",
    "release": "portalcubed:portal_gun.default.release",
    "cannot_grab": "portalcubed:portal_gun.default.cannot_grab",
    "hold_loop": "portalcubed:portal_gun.default.hold_loop",
    "grab": {
      "sound": "portalcubed:portal_gun.default.grab",
      "length": 28
    }
  }
}
```
```
{
  "name": {
    "translate": "portal_gun_skin.portalcubed.black_hole_crossbow"
  },
  "item": "portalcubed:items/portal_guns/black_hole_crossbow",
  "weight": 27,
  "sounds": {
    "primary_shoot": "minecraft:item.crossbow.shoot",
    "secondary_shoot": "minecraft:item.crossbow.shoot",
    "fizzle": "minecraft:item.crossbow.loading_middle"
  }
}
```

More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/assets/portalcubed/portal_gun_skins
