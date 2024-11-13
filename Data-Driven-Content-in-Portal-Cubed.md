Many of Portal Cubed's features are data driven, allowing for expansion through datapacks.  Such features include Signage, Construct Sets, Portal Types, Portal Gun Skins, and Portal Gun Crosshairs.  This page documents the formats for these features, and provides examples to aid in their creation.

# Signage

Signage images are controlled by files at `data/namespace/signage`, and are structured according to the following format:

* The root tag
  * **`clean_texture`**: Optional.  A namespaced texture path starting at the `textures` folder.  
  * **`dirty_texture`**: Optional.  A namespaced texture path starting at the `textures` folder.
  * **`name`**: A JSON text component for the name of the signage.
  * **`size`**: The size of the signage, either `small` or `large`.

_Note: Both `clean_texture` and `dirty_texture` are optional, but at least one must be present.  It is recommended to place your signage textures in `namespace/signage`, as this will automatically make them emissive._
### Example: 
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

The structures placed by the Construction Cannon are controlled by files at `data/namespace/construct_sets`, and are structured according to the following format:

* The root tag
  * **`material`**: An item tag for materials that will be accepted as payment to place this construct.  All constructs that use this tag will be grouped together.
  * **`type`**: The type of construct to be placed.  Possible values are `single` and `pillar`.  `single` is used when a construct is always the same orientation when placed, such as a single block.  `pillar` is used for constructs that can be rotated.
  * **`chooser`**: Required when `type` is `pillar`.  Determines how the construct is placed.  Possible values are `clicked_face` (acts like logs) and `player_facing` (acts like pistons).
  * **`preview`**: Required when `type` is `pillar`.  Determines how the construct will display in the construction cannon GUI.  Possible values are `horizontal` and `vertical`, with each using the associated construct defined below.
  * **`construct`**: Required when `type` is `single`.  This is the construct that is placed.  Refer to the note at the end of this section on how to get this part of the file from an ingame structure.
  * **`vertical`**: Required when `type` is `pillar`.  This is the construct that is placed in the `vertical` orientation.  Refer to the note at the end of this section on how to get this part of the file from an ingame structure.
  * **`horizontal`**: Required when `type` is `pillar`.  This is the construct that is placed in the `horizontal` orientation.  Refer to the note at the end of this section on how to get this part of the file from an ingame structure.

*Note: Exporting a construct - With your construct built ingame, run the following command: `/portalcubed create_construct x1 y1 z1 x2 y2 z2 <construct name>`.  This will create a file of the same name at `generated/minecraft/constructs` in your world's folder.  Use the contents of this file as the value for the `construct`, `vertical`, and `horizontal` fields.*
### Examples:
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









