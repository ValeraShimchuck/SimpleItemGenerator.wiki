Since `1.2.0` attributes were added to configuration.

## Example

```yaml
items:
  custom-chestplate:
    item:
      # default item parameters
      material: DIAMOND_CHESTPLATE
      name: <red><bold>Super chestplate
      lore:
      - <dark_gray>>> <aqua>This chestplate is unbreakable
      item-flags:
      - HIDE_UNBREAKABLE
      - HIDE_ENCHANTMENTS
      enchantments:
        minecraft:luck_of_the_sea: 1
      unbreakable: true
      # there our attributes start
      attributes:
      - operation: ADD_VALUE # operation, info https://minecraft.wiki/w/Attribute#Operations
        name: test # optional, should be unique if not optional
        attribute: MAX_HEALTH # attribute type
        amount: 10 # value of the attribute
        slot: CHEST # optional, supported since 1.9
    usage:
      cancel: false
```

## Slot
There supported values in `slot` parameter:
```
ANY
MAINHAND
OFFHAND
FEET
LEGS
CHEST
HEAD
// supported since 1.20.5
BODY
ARMOR
HAND
```

## Attributes
There supported values in `attribute` parameter:
```
1.8+
ATTACK_DAMAGE
MAX_HEALTH
FOLLOW_RANGE
KNOCKBACK_RESISTANCE
MOVEMENT_SPEED
JUMP_STRENGTH
ZOMBIE_SPAWN_REINFORCEMENTS

1.9+
ATTACK_SPEED
ARMOR
ARMOR_TOUGHNESS
LUCK

1.12+
FLYING_SPEED

1.14+
ATTACK_KNOCKBACK

1.20.2+
MAX_ABSORPTION

1.20.5+
SCALE
STEP_HEIGHT
ENTITY_INTERACTION_RANGE
BLOCK_INTERACTION_RANGE
GRAVITY
SAFE_FALL_DISTANCE
BLOCK_BREAK_SPEED

1.21+
BURNING_TIME
EXPLOSION_KNOCKBACK_RESISTANCE
MINING_EFFICIENCY
MOVEMENT_EFFICIENCY
OXYGEN_BONUS
SNEAKING_SPEED
SUBMERGED_MINING_SPEED
SWEEPING_DAMAGE_RATION
WATER_MOVEMENT_EFFICIENCY

1.21.2+
TEMPT_RANGE
```
Information about what each value can do can be found [there](https://minecraft.wiki/w/Attribute#Attributes).