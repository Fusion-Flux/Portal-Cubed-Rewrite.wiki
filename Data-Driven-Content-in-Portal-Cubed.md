Many of Portal Cubed's features are data driven, allowing for expansion through datapacks.  Such features include Signage and Construct Sets, with more likely to come in the future.  This page documents the formats for these features, and provides examples to aid in their creation.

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
