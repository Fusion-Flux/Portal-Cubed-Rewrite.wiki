Portal Cubed adds a number of new Item Components to control the behaviors of its items.  This page documents those components, what fields they have, and any limitations that may apply.

# Portal Gun Settings

`portalcubed:portal_gun_settings` can be used to create portal guns with preset skins, portal settings, and more.  **It is important to note that the component currently only works on the Portal Gun (`portalcubed:portal_gun`), and will not function if added to another item.**

### Format

The Portal Gun Settings component has the following fields:
- `skin`: A quoted namespaced string of which [Portal Gun Skin](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Asset-Driven-Content-in-Portal-Cubed#portal-gun-skins) to use.
- `crosshair`: An object with the following fields:
  - `type`: A quoted namespaced string of which [Crosshair Type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Asset-Driven-Content-in-Portal-Cubed#portal-gun-crosshairs) to use.
  - `enable_last_placed`: A boolean for whether or not the crosshair should show an icon for the portal that was most recently placed.  Not all crosshairs support this, but enabling it on a crosshair without this functionality does nothing.
- `portals`: An object with the following fields:
  - `primary` / `secondary`: Optional objects that control the settings for each portal.  At least one must be present, with the following fields:
    - `type`: A quoted namespaced string for which [Portal Type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#portal-types) to use.
    - `color`: A String that can be an integer color, a hex code, a named color, or `jeb_`.  `jeb_` portals can optionally have an offset to shift the color cycling by, written as `jeb_:<value>` 
    - `pair`: An optional quoted string for the Pair Key of the portal.
    - `tracer`: A Boolean for whether or not the portal should have a Tracer.
    - `render`: A Boolean for whether or not the portal should be see-through.  If the selected portal type does not support being see-through, nothing will happen if this is enabled.
    - `validate`: A Boolean for whether or not the portal should validate its placement.
- `last_shot`: Optional.  If present, sets the polarity that the portal gun most recently fired.  Must be either `primary` or `secondary`.

### Examples
```
/give @p portalcubed:portal_gun[portalcubed:portal_gun_settings={skin:"portalcubed:default",active:primary,portals:{primary:{type:"portalcubed:round",validate:true,render:true,tracer:true,color:"blue"}},crosshair:{type:"portalcubed:round",enable_last_placed:true}}]

/give @p portalcubed:portal_gun[portalcubed:portal_gun_settings={portals:{primary:{type:"portalcubed:round",color:"2396924",render:1b,validate:1b,tracer:1b,pair:"Pair 1"},secondary:{type:"portalcubed:round",color:"#FF2929",render:1b,validate:1b,tracer:1b,pair:"Pair 1"}},skin:"portalcubed:nylium",crosshair:{type:"portalcubed:none",enable_last_placed:0b},active:"secondary"}]

/give @p portalcubed:portal_gun[portalcubed:portal_gun_settings={skin:"portalcubed:default",active:secondary,portals:{secondary:{type:"portalcubed:bad_apple",validate:true,render:true,tracer:true,color:"jeb_:8"}},crosshair:{type:"portalcubed:round",enable_last_placed:true}}]
```

# Construction Cannon Settings

`portalcubed:cannon_settings` is used to control the settings of a Construction Cannon.  **It is important to note that the component currently only works on the Construction Cannon (`portalcubed:construction_cannon`), and will not function if added to another item.**

### Format
The Construction Cannon Settings component has the following fields:
- `material`: Optional, the selected [material](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#construct-sets).
- `construct`: Optional, the selected [construct](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#construct-sets).
- `preview`: Boolean for whether or not the placement preview is shown.
- `preview_opacity`: Float for the opacity of the placement preview, if enabled.  Values should be between 0 and 1.
- `replace_mode`: Boolean for whether or not the Construction Cannon is set to Replace Mode.

### Examples
```
/give @p portalcubed:construction_cannon[portalcubed:cannon_settings={replace_mode:1b,preview_opacity:1,preview:1b,material:"portalcubed:portal_1_white_panel_materials",construct:"portalcubed:panels/portal_1_white/portal_1_white_panel"}]

/give @p portalcubed:construction_cannon[portalcubed:cannon_settings={replace_mode:0b,preview_opacity:0.25,preview:1b,material:"portalcubed:white_panel_materials",construct:"portalcubed:panels/white/white_2x1_panel"}]
```

# Fall Sound

`portalcubed:fall_sound` can be used to create feet armor equipment that play a sound when landing after a fall from a specific height.  This is used by the Long Fall Boots and Advanced Knee Replacements to play a sound when bracing a fall.

### Format

The Fall Sound component has the following fields:
- `distance`: An positive non-zero integer for how far you need to fall for the sound to play, in blocks.
- `sound`: A sound event to play when falling the required distance.

### Examples

```
/give @p portalcubed:long_fall_boots[portalcubed:fall_sound={distance:10,sound:"entity.cow.ambient"}]

/give @p portalcubed:advanced_knee_replacements[portalcubed:fall_sound={distance:5,sound:"portalcubed:floor_button.portal_1.release"}]

/give @p minecraft:netherite_boots[portalcubed:fall_sound={distance:1,sound:"minecraft:ambient.cave"}]
```

# Prop Variant

`portalcubed:prop_variant` can be used to change what variant of a prop an item placed.  **It is important to note that the component currently only works on Prop items, and will not function if added to another item.**

### Format

The Prop Variant component takes a single integer for what prop variant to use.

### Examples

```
/give @p portalcubed:storage_cube[portalcubed:prop_variant=2]

/give @p portalcubed:mug[portalcubed:prop_variant=6]

/give @p portalcubed:radio[portalcubed:prop_variant=4]
```

# Radio Track

`portalcubed:radio_track` can be used to change what sound a Radio plays.  The sound will loop upon completion.  **It is important to note that the component currently only works on Radios (`portalcubed:radio`), and will not function if added to another item, even if that item is a different prop with an ambient sound.**

### Format

The Radio Track component takes a single sound event.  If the chosen sound effect has multiple randomized sounds, the sound is randomized once upon placement and the selected variant is looped repeatedly, rather than rerolling each loop.

### Examples
```
/give @p portalcubed:radio[portalcubed:radio_track="minecraft:ambient.cave"]

/give @p portalcubed:radio[portalcubed:radio_track="minecraft:music_disc.creator_music_box"]
```

# Selected Large Signage

`portalcubed:selected_large_signage` can be used to give a Large Signage item with a preselected image.  **It is important to note that the component currently only works on types of Large Signage (`portalcubed:large_signage` and `portalcubed:aged_large_signage`), and will not function if added to another item.**

### Format

The Selected Large Signage component takes a single quoted namespaced string for what signage image is selected.

### Examples
```
/give @p portalcubed:large_signage[portalcubed:selected_large_signage="portalcubed:cake"]

/give @p portalcubed:large_signage[portalcubed:selected_large_signage="portalcubed:cube_on_button"]
```

# Selected Small Signage

`portalcubed:selected_small_signage` can be used to give a Small Signage item with preselected images.  **It is important to note that the component currently only works on types of Small Signage (`portalcubed:small_signage` and `portalcubed:aged_small_signage`), and will not function if added to another item.  Additionally, the block will still only place with one active quadrant, meaning you have to manually enable the others OR include a blockstate component.**

### Format

The Selected Small Signage component has the following fields:
- `top_left`: An optional quoted namespaced string for what signage image should be displayed in the top left quadrant.
- `top_right`: An optional quoted namespaced string for what signage image should be displayed in the top right quadrant.
- `bottom_left`: An optional quoted namespaced string for what signage image should be displayed in the bottom left quadrant.
- `bottom_right`: An optional quoted namespaced string for what signage image should be displayed in the bottom right quadrant.

### Examples
```
/give @p portalcubed:small_signage[portalcubed:selected_small_signage={top_left:"portalcubed:dot_1",top_right:"portalcubed:dot_2",bottom_left:"portalcubed:dot_3",bottom_right:"portalcubed:dot_4"}]

/give @p portalcubed:small_signage[portalcubed:selected_small_signage={top_left:"portalcubed:creeper}]

/give @p portalcubed:small_signage[portalcubed:selected_small_signage={bottom_left:"portalcubed:direction_arrow_up",top_right:"portalcubed:direction_arrow_down"}]
```

# Lemonade Armed

`portalcubed:lemonade_armed` can be used to give a lemonade in its "armed" state.  **It is important to note that the component currently only works on Lemonades (`portalcubed:lemonade`), and will not function if added to another item.**

### Format

The Lemonade Armed component has no additional fields.

### Example
```
/give @p portalcubed:lemonade[portalcubed:lemonade_armed={}]
```

# Configurable Test Element

`portalcubed:configurable_test_element` is used to give our configurable test element blocks a tooltip indicating that they can be configured with the hammer.

### Format

The Configurable Test Element component has no additional fields.

### Example

```
/give @p portalcubed:lemon[portalcubed:configurable_test_element={}]
```

