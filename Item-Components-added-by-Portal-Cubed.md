Portal Cubed adds a number of new Item Components to control the behaviors of its items.  This page documents those components, what fields they have, and any limitations that may apply.

# Portal Gun Settings

`portalcubed:portal_gun_settings` can be used to create portal guns with preset skins, portal settings, and more.  **It is important to note that the component currently only works on the Portal Gun (`portalcubed:portal_gun`), and will not function if added to another item.**

### Format

The Portal Gun Settings component has the following fields:
- `skin`: A quoted namespaced string of which [Portal Gun Skin](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Asset-Driven-Content-in-Portal-Cubed#portal-gun-skins) to use.
- `crosshair`: An object with the following fields:
  - `type`: A quoted namespaced string of which [Crosshair Type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Asset-Driven-Content-in-Portal-Cubed#portal-gun-crosshairs) to use.
  - `enable_last_placed`: A boolean for whether or not the crosshair should show an icon for the portal that was most recently shot.  Not all crosshairs support this, and enabling it on a crosshair without this functionality does nothing.
- `portals`: An object with the following fields:
  - `primary` / `secondary`: Optional objects that control the settings for each portal.  At least one must be present, with the following fields:
    - `type`: A quoted namespaced string for which [Portal Type](https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/wiki/Data-Driven-Content-in-Portal-Cubed#portal-types) to use.
    - `color`: An object with the following fields:
      - `type`: Either `constant` or `jeb`.
      - `value`: If `type` is `constant`, the value of what color to use.  Can be represented as a packed integer or array of rgb values.
      - `color_offset`: If `type` is `jeb`, an optional integer to offset the cycling color.  
    - `pair: An optional quoted string for the Pair Key of the portal.
    - `tracer`: A Boolean for whether or not the portal should have a Tracer.
    - `render`: A Boolean for whether or not the portal should be see-through.  If the selected portal type does not support being see-through, nothing will happen if this is enabled.
    - `validate`: A Boolean for whether or not the portal should validate its placement.
- `active`: Sets the portal that the gun shot most recently.  Must be either `primary` or `secondary`.

### Examples
```
/give @p portalcubed:portal_gun[portalcubed:portal_gun_settings={skin:"portalcubed:default",active:primary,portals:{primary:{type:"portalcubed:round",validate:true,render:true,tracer:true,color:{type:constant,value:[1,1,1]}}},crosshair:{type:"portalcubed:round",enable_last_placed:true}}]

/give @p portalcubed:portal_gun[portalcubed:portal_gun_settings={portals:{primary:{type:"portalcubed:round",color:{type:"constant",value:2396924},render:1b,validate:1b,tracer:1b,pair:"Pair 1"},secondary:{type:"portalcubed:round",color:{type:"constant",value:16748062},render:1b,validate:1b,tracer:1b,pair:"Pair 1"}},skin:"portalcubed:nylium",crosshair:{type:"portalcubed:none",enable_last_placed:0b},active:"secondary"}]

/give @p portalcubed:portal_gun[portalcubed:portal_gun_settings={portals:{primary:{type:"portalcubed:bad_apple",color:{type:"jeb"},render:1b,validate:1b,tracer:0b},secondary:{type:"portalcubed:bad_apple",color:{type:"jeb",color_offset:8},render:1b,validate:1b,tracer:0b}},skin:"portalcubed:default",crosshair:{type:"portalcubed:round",enable_last_placed:1b},active:"primary"}]
```