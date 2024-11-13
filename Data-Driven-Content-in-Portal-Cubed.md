Many of Portal Cubed's features are data driven, allowing for expansion through datapacks.  Such features include Signage, Construct Sets, Portal Types, Portal Gun Skins, and Portal Gun Crosshairs.  This page documents the formats for these features, and provides examples to aid in their creation.

# Signage
Signage are images that are selectable in the `Large Signage`, `Small Signage`, `Aged Large Signage`, and `Aged Small Signage` blocks.  They serve as decoration and indicators for test chambers.
### Format
Signage images are controlled by files at `data/namespace/signage`, and are structured according to the following format:
  * **`clean_texture`**: Optional.  A namespaced texture path starting after the `textures` folder.  
  * **`dirty_texture`**: Optional.  A namespaced texture path starting after the `textures` folder.
  * **`name`**: A JSON text component for the name of the signage.
  * **`size`**: The size of the signage, either `small` or `large`.

_Note: Both `clean_texture` and `dirty_texture` are optional, but at least one must be present.  It is recommended to place your signage textures in `namespace/signage`, as this will automatically make them emissive._
### Example 
```
{
  "clean_texture": "portalcubed:signage/large_signage_blank",
  "aged_texture": "portalcubed:signage/aged_large_signage_blank",
  "name": {
    "translate": "signage.portalcubed.large_signage.blank"
  },
  "size": "large"
}
```
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/1.20/src/main/resources/data/portalcubed/signage

# Construct Sets
Constructs are structures placed by the Construction Cannon.  Construct Sets control how one or more constructs are placed by the cannon.
### Format
The structures placed by the Construction Cannon are controlled by files at `data/namespace/construct_sets`.  Construct sets are structured according to the following format:

  * **`material`**: An item tag for materials that will be accepted as payment to place this construct.  All constructs that use this tag will be grouped together.
  * **`type`**: The type of construct to be placed.  Possible values are `single` and `pillar`.  `single` is used for constructs that cannot be rotated, and are always placed the same.  `pillar` is used for constructs that can be rotated.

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
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/1.20/src/main/resources/data/portalcubed/construct_sets

# Portal Types
Portal Types are cosmetic skins for portals.
### Format
Portal types are controlled by files at `data/namespace/portal_type`, and are structured according to the following format:

  * **`name`**: A JSON text component for the name of the portal.
  * **`default_primary_color`**: A hex color code for the default primary color of this portal type.
  * **`default_secondary_color`**: A hex color code for the default secondary color of this portal type.
  * **`can_see_through`**: Optional, defaults to `true`.  A boolean that controls if the portal can be seen through when it is open.
  * **`weight`**: Optional, defaults to `0`.  An integer weight value for manually controlling the order that portal types are listed in the portal gun customization menu.  Higher values are weighted to the bottom of the list.  If two portal types have the same weight, they are sorted alphabetically by ID.
  * **`group`**: Optional.  A string identifier.  If two portal types share a group, they become part of a collapsible group in the portal gun customization GUI.  The highest weight of a grouped portal type determines where the group is sorted in the GUI.
  * **`locked`**: Optional, defaults to `false`.  A boolean to control whether or not this portal type is locked by default.  Portal types can be assigned as a reward for earning advancements, much like recipes and experience.
  * **`sounds`**: A list of sounds that this portal type uses.  Has three categories - `shared`, `primary`, and `secondary`.  If `primary` is present, `secondary` must also be.  `shared` can be present regardless of the other two, as long as the sounds defined in each don't overlap.  For example, if `open` is defined in `shared`, `close` and `travel` should be defined in both `primary` and `secondary`.
    * **`shared`**: A list of sounds to be used by both the primary and secondary portal.
      * **`open`**: A sound event.  Used when the portal opens.
      * **`close`**: A sound event.  Used when the portal closes.
      * **`travel`**: A sound event.  Used when something travels through the portal.  
    * **`primary`**: A list of sounds to be used by the primary portal only.
      * **`open`**: A sound event.  Used when the portal opens.
      * **`close`**: A sound event.  Used when the portal closes.
      * **`travel`**: A sound event.  Used when something travels through the portal.  
    * **`secondary`**: A list of sounds to be used by the secondary portal only.
      * **`open`**: A sound event.  Used when the portal opens.
      * **`close`**: A sound event.  Used when the portal closes.
      * **`travel`**: A sound event.  Used when something travels through the portal.  
      * (note: these three are placeholder for now, probably will change once we actually implement these ingame.  probably will be changed to `open`, `close`, `enter`, `exit`, and possibly others.)
  * **`textures`**: A list of textures the portal uses.
    * **`open`**: A namespaced texture path starting after the `textures` folder.  This texture is used when the portal is open.
    * **`closed`**: A namespaced texture path starting after the `textures` folder.  This texture is used when the portal is closed.
    * **`stencil`**: A namespaced texture path starting after the `textures` folder.  Only present if `can_see_through` is `true`.
    * **`tracer`**: A namespaced texture path starting after the `textures` folder.  Shown when a portal is obstructed to help locate it.


### Examples
```
h
```
More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/1.20/src/main/resources/data/portalcubed/portal_types (note: this doesn't exist yet)



