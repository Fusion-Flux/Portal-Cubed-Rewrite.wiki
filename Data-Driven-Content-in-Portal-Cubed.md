Many of Portal Cubed's features are data driven, allowing for expansion through datapacks.  Such features include Signage, Construct Sets, and Portal Types, with more likely to come in the future.  This page documents the formats for these features, and provides examples to aid in their creation.

# Signage
Signage are images that are selectable in the `Large Signage`, `Small Signage`, `Aged Large Signage`, and `Aged Small Signage` blocks.  They serve as decoration and indicators for test chambers.
### Format
Signage images are controlled by files at `data/namespace/portalcubed`.  There are two subfolders, `small_signage` and `large_signage`, for the respective sign sizes.  Signage are sorted alphabetically by filename, and are structured according to the following format:
  * **`clean_texture`**: Optional.  A namespaced texture path starting after the `textures` folder.
  * **`aged_texture`**: Optional.  A namespaced texture path starting after the `textures` folder.
  * **`name`**: A [JSON text component](https://minecraft.wiki/w/Text_component_format) for the name of the signage.

_Note: Both `clean_texture` and `aged_texture` are optional, but at least one must be present.  **Signage textures must be on both the block atlas and GUI atlas to work properly** - if you place your signage texture at `namespace/textures/signage`, it will be added to both automatically._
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
The structures placed by the Construction Cannon are controlled by files at `data/namespace/portalcubed/construct_set`.  Construct sets are structured according to the following format:

  * **`material`**: An item tag for materials that will be accepted as payment to place this construct.  All constructs that use this tag will be grouped together.
  * **`type`**: The type of construct to be placed.  Possible values are `single` and `pillar`.  `single` is used for constructs that cannot be rotated, and is always placed the same.  `pillar` is used for constructs that can be rotated.

When `type` is `single`:
  * **`construct`**: The construct that is placed.  Refer to [Commands Added By Portal Cubed](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Commands-added-by-Portal-Cubed#create-construct) on how to get this part of the file from an ingame structure.
  * **`cost`**: Optional, defaults to the number of blocks in the construct.  Allows you to override the amount of materials consumed when placing the construct.  

When `type` is `pillar`:
  * **`chooser`**: Determines how the construct is placed.  Possible values are `clicked_face` (acts like logs) and `player_facing` (acts like pistons).
  * **`preview`**: Optional, defaults to `vertical`.  Determines how the construct will display in the construction cannon GUI.  Possible values are `horizontal` and `vertical`, with each using the associated construct defined below.
  * **`vertical`**: The construct that is placed in the `vertical` orientation.  Refer to [Commands Added By Portal Cubed](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Commands-added-by-Portal-Cubed#create-construct) on how to get this part of the file from an ingame structure.
  * **`horizontal`**: The construct that is placed in the `horizontal` orientation.  Refer to [Commands Added By Portal Cubed](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Commands-added-by-Portal-Cubed#create-construct) on how to get this part of the file from an ingame structure.
  * **`cost`**: Required if the number of blocks in the `horizontal` and `vertical` constructs differ, otherwise optional.  Allows you to override the amount of materials consumed when placing the construct.  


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
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/data/portalcubed/portalcubed/construct_set

# Portal Types
Portal Types are cosmetic variants for portals.

### Format
Portal types are controlled by files at `data/namespace/portalcubed/portal_type`, and are structured according to the following format:

  * **`name`**: A [JSON text component](https://minecraft.wiki/w/Text_component_format) for the name of the portal.
  * **`default_primary_color`**: A packed integer RGB value or an array of decimal RGB values for the default color of this portal type's primary portal.
  * **`default_secondary_color`**: A packed integer RGB value or an array of decimal RGB values for the default color of this portal type's secondary portal.
  * **`sounds`**: Optional.  Lists of sounds the portal type uses.  See the section below for more details.
  * **`textures`**: Lists of textures the portal type uses.  See the section below for more details.
  * **`stencil`**: Optional.  A namespaced texture path starting after the `textures` folder, or a set of namespaced `front` and `back` texture paths.  If present, will make the portal see-through when open, in the shape of the stencil texture(s).  When standing in a portal, a 3D mesh in the shape of the stencil is generated to add extra depth and prevent camera clipping.  For portals with weirdly-shaped stencils, it is recommended to split it into `front` and `back` stencil textures, with the back stencil being a solid shape encompassing the entire area of the front stencil.  Otherwise, defining a single texture uses it for both halves.
  * **`place_animation`**: Optional, defaults to `expand_all_center` with `linear` easing over 3 ticks.  Controls the animation that plays when the portal is placed.  See the section below for more details.

**Sounds**

There are three categories for sounds - `shared`, `primary`, and `secondary`.  Sounds defined in `shared` are used for both the primary and secondary portal.  Sounds defined in `primary` or `secondary` are used for that respective portal polarity.  All three categories are optional and can be mixed, though if a sound is defined in both `shared` and a specific polarity, the polarity will take priority.  

* **`sounds`**
  * **`shared` | `primary` | `secondary`** 
    * **`open`**: Optional, plays no sound if excluded.  A sound event that plays when the portal opens.
    * **`cant_open`**: Optional, plays no sound if excluded.  A sound event that plays when a portal attempts to open but fails.
    * **`close`**: Optional, plays no sound if excluded.  A sound event that plays when the portal is removed, for any reason.
    * **`travel`**: Optional, plays no sound if excluded.  A sound event that plays when something travels through the portal. 
    * **`ambient`**: Optional, plays no sound if excluded.  A looping sound event that plays from the portal while it is placed.  In addition to specifying just a sound event to loop, a `delay` field can also be present, taking an integer or integer provider for number of ticks to between loops.  

**Textures**

Portal textures belong to a new atlas type, `portalcubed:portals`.  Textures placed into `assets/namespace/textures/portals` are automatically added to this atlas and can be used by portals, or you can add new atlas sources manually like with vanilla atlases.  Portal textures are recommended to be a 1:2 aspect ratio (16x32 for vanilla resolution), but are not required to be.

Portal types have three texture types: `open`, `closed`, and `tracer`.  `open` and `closed` are used depending on whether or not the portal is able to be traveled through.  `tracer` is used when the portal is obstructed, to help track its position through walls or other opaque objects.  There are two ways to define the textures used for these types - a single texture path, or a set of layers.

When using a single texture path:
* **`textures`**
  * **`open` | `closed` | `tracer`**: A namespaced texture path starting after the `textures` folder.  This texture is tinted by default.

When using layers:
* **`textures`**
  * **`open` | `closed` | `tracer`**
    * {
    * **`texture`**:  A namespaced texture path starting after the `textures` folder.
    * **`tint`**:  Whether or not this layer should be tinted to the portal color.
    * **`offset`**: Optional.  An offset for this layer relative to the surface the portal is placed on.  Defaults to 0.
    * }

Each layer is required to have a `texture` and `tint` field, as well as optionally having an offset. This is useful for portal types where you may not want the entire portal texture to be tinted to the color of the portal, or want to have translucent textures in front of the stencil/other layers.

**Place Animation**

When shooting a portal, the animation that plays when the portal is placed on a surface can be customized.  The animation, optionally with an easing function to use, can be set in the `place_animation` field of the portal type file.

* **`place_animation`**: One of the listed place animations in the section below.  `linear` easing with a duration of 3 ticks is used by default

-or-

* **`place_animation`**
  * **`type`**: One of the listed place animations in the section below.
  * **`easing`**: An easing type.  See https://easings.net/ for supported easing types other than `linear`.  The easing type must be written in snake_case as opposed to the site's camelCase listings, and is **not** prefixed with `ease`.  Defaults to `linear`.
  * **`duration`**: The duration of the open animation, in ticks.  Defaults to 3.

The possible animation types are:
- `pop_in` - The portal appears as soon as it is placed with no animation.
- `expand_all_center` - The portal expands both vertically and horizontally from the center until it reaches the correct size.
- `expand_vertical_top`, `expand_vertical_center`, `expand_vertical_bottom` - The portal expands vertically until it reaches the correct size, starting from the location specified.
- `expand_horizontal_left`, `expand_horizontal_center`, `expand_horizontal_right` - The portal expands horizontally until it reaches the correct size, starting from the location specified.



### Examples
```
{
  "name": {
    "translate": "portal_type.portalcubed.round"
  },
  "default_primary_color": 2396924,
  "default_secondary_color": 16748062,
  "sounds": {
    "shared": {
      "cant_open": "portalcubed:portal_type.default.cant_open",
      "travel": "portalcubed:portal_type.default.travel",
      "ambient": "portalcubed:portal_type.default.ambient"
    },
    "primary": {
      "open": "portalcubed:portal_type.default.open.primary",
      "close": "portalcubed:portal_type.default.close.primary"
    },
    "secondary": {
      "open": "portalcubed:portal_type.default.open.secondary",
      "close": "portalcubed:portal_type.default.close.secondary"
    }
  },
  "textures": {
    "open": [
      {
      "texture": "portalcubed:portals/round/round_portal_open",
      "tint": true
      },
      {
      "texture": "portalcubed:portals/round/round_portal_open_overlay",
      "tint": true,
      "offset": 0.005
      }
    ],
    "closed": [
      {
      "texture": "portalcubed:portals/round/round_portal_closed",
      "tint": true
      },
      {
      "texture": "portalcubed:portals/round/round_portal_open",
      "tint": true
      },
      {
      "texture": "portalcubed:portals/round/round_portal_closed_overlay",
      "tint": true,
      "offset": 0.005
      }
    ],
    "tracer": "portalcubed:portals/round/round_portal_tracer"
  },
  "stencil": "portalcubed:portals/round/round_portal_stencil"
}

```
```
{
  "name": {
    "translate": "block.minecraft.nether_portal"
  },
  "default_primary_color": 7608274,
  "default_secondary_color": 7608274,
  "group": "dimension_portals",
  "locked": true,
  "sounds": {
    "shared": {
      "open": "minecraft:item.flintandsteel.use",
      "cant_open": "minecraft:entity.item.break",
      "close": "minecraft:block.glass.break",
      "travel": "portalcubed:portal_type.dimension_portal.travel",
      "ambient": {
        "sound": "minecraft:block.portal.ambient",
        "delay": {
          "type": "uniform",
          "min_inclusive": 100,
          "min_inclusive": 500
        }
      }
    }
  },
  "textures": {
    "open": [
      {
        "texture": "portalcubed:portal/nether_portal/nether_portal_frame",
        "tint": false
      },
      {
        "texture": "portalcubed:portal/nether_portal/nether_portal_frame",
        "tint": false,
        "offset": 0.01
      },
      {
        "texture": "portalcubed:portal/nether_portal/nether_portal_open",
        "tint": true,
        "offset": 0.01
      }
    ],
    "closed": [
      {
        "texture":"portalcubed:portal/nether_portal/nether_portal_frame",
        "tint": false
      },
      {
        "texture": "portalcubed:portal/nether_portal/nether_portal_frame",
        "tint": false,
        "offset": 0.01
      }
    ],
    "tracer": [
      {
        "texture": "portalcubed:portal/nether_portal/nether_portal_tracer",
        "tint": true
      },
      {
        "texture": "portalcubed:portal/nether_portal/nether_portal_tracer_overlay",
        "tint": false
      }
    ]
  },
  "stencil": "portalcubed:portal/nether_portal/nether_portal_stencil",
  "place_animation": {
    "type": "pop_in",
    "easing": "linear",
    "duration": 1
  }
}
```
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/data/portalcubed/portalcubed/portal_type
