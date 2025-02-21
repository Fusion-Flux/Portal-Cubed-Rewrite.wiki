Portal Cubed adds custom advancement triggers for some of its advancements.  This page documents those triggers and how to use them.

# Configure Test Element
`portalcubed:configure_test_element` can be used to award an advancement for players that configure certain properties of test elements.  

## Format

- **`conditions`**:
  - **`test_element_settings`** - A list of test element settings to check for.  Configuring any of the settings listed will satisfy the trigger.

The possible test element settings are:
- `pedestal_button/timer`
- `pedestal_button/base/toggle`
- `pedestal_button/base/position`
- `small_signage/quadrant_toggle`
- `small_signage/image`
- `large_signage/image`

## Example
```
      "trigger": "portalcubed:configure_test_element",
      "conditions": {
        "test_element_settings": [
          "portalcubed:pedestal_button/timer",
          "portalcubed:pedestal_button/base/toggle",
          "portalcubed:pedestal_button/base/position"
        ]
      }
```

# Entity on Button
`portalcubed:entity_on_button` can be used to award an advancement to players that are nearby when a specific entity activates a floor button.  

## Format

- **`conditions`**:
  - **`button:`**
    - **`blocks`** - A block predicate.  Because the advancement is only awarded when a button activates, only floor button types work here.
  - **`entity`** - An entity ID, list of entity IDs, or entity type tag.


## Example
```
      "trigger": "portalcubed:entity_on_button",
      "conditions": {
        "button": {
          "blocks": "portalcubed:cube_button"
        },
        "entity": {
          "type": "#portalcubed:cube_shaped_entity"
        }
      }
```
