Many of Portal Cubed's features are asset driven, allowing for expansion through resource packs.  Such features include Portal Gun Skins and Portal Gun Crosshairs, with more likely to come in the future.  This page documents the formats for these features, and provides examples to aid in their creation.


# Portal Gun Skins

Portal Gun Skins control the appearance and sounds of a portal gun.

### Format

Portal Gun Skins are controlled by files at `assets/namespace/portalcubed/portal_gun_skins`, and are structured according to the following format:

* **`name`**: A [JSON text component](https://minecraft.wiki/w/Text_component_format) for the name of the portal gun skin.
* **`item_model`**: A namespaced path to an [item model definition](https://minecraft.wiki/w/Items_model_definition), as would be used in the `minecraft:item_model` component
* **`inactive_color`**: Optional.  A color to use for the polarity tint source when the portal gun has not fired any portals.
* **`locked`**: Optional, defaults to `false`.  A boolean to control whether or not this portal gun skin is locked by default.  Portal gun skins can be assigned as a reward for earning advancements, much like recipes and experience points.
* **`sounds`**
  * **`primary_shoot`**: Optional.  A sound event to play when this portal gun skin fires a primary portal.
  * **`secondary_shoot`**: Optional.  A sound event to play when this portal gun skin fires a secondary portal.
  * **`fizzle`**: Optional.  A  sound event to play when this portal gun skin has its portals reset.
  * **`release`**: Optional.  A sound event to play when this portal gun skin releases a held object.
  * **`hold_loop`**: Optional.  A sound event that is looped while this portal gun holds an object
  * **`cannot_grab`**: Optional.  A sound event to play when this portal gun skin attempts to grab something, but cannot.
  * **`grab`**
    * **`sound`**: Optional.  A sound event to play when this portal gun skin successfully grabs an object.
    * **`length`**: The length of the grab sound, in ticks.  After this many ticks have passed since successfully grabbing, the `hold_loop` sound starts, if one is present.  Required if a grab sound is present.


### Examples
```
{
  "name": {
    "translate": "portal_gun_skin.portalcubed.portal_gun"
  },
  "item_model": "portalcubed:portal_guns/portal_gun",,
  "inactive_color": -13553359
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
  "item_model": "portalcubed:items/portal_guns/black_hole_crossbow",
  "sounds": {
    "primary_shoot": "minecraft:item.crossbow.shoot",
    "secondary_shoot": "minecraft:item.crossbow.shoot",
    "fizzle": "minecraft:item.crossbow.loading_middle"
  }
}
```

More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/assets/portalcubed/portalcubed/portal_gun_skin

# Portal Gun Crosshairs

The crosshair used by a held portal gun can be customized.  

### Format
Portal gun crosshairs are controlled by files at `assets/namespace/portalcubed/portal_gun_crosshair_type`, and are structured according to the following format:

* **`name`**: A [JSON text component](https://minecraft.wiki/w/Text_component_format) for the name of the crosshair.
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

More examples can be found here: https://github.com/Fusion-Flux/Portal-Cubed-Rewrite/tree/main/src/main/resources/assets/portalcubed/portalcubed/portal_gun_crosshair_type