# Item appearance
To define the item`s appearance you should insert `item` property in yours item configuration like this:
```yaml
items:
  your-custom-item:
    item:
      ... # yours item appearance properties
```

## ItemsAdder hook
If you have ItemsAdder, you can grab the appearance from it like this:
```yaml
items:
  your-custom-item-with-ia-look:
    item: '[itemsadder] examplenamespace:itemkey'
```
## Material
Material of the item is only required property in `item`, possible values as for 1.21.4 can be found [here](https://jd.papermc.io/paper/1.21.4/org/bukkit/Material.html).
Example material:
```yaml
items:
  material-example:
    item:
      material: BLAZE_ROD
```
## Name and lore
Supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html) and PlaceholderAPI placeholders within themself.  Example usage of those properties:
```yaml
items:
  item-with-display-text:
    item:
      name: "<gold>Really cool item"
      lore:
      - "<white>Your name is <yellow>%player_name%" # to use this example, you should install Player PAPI expansion
      - "<white>Next line"
```
## Custom Model Data
Custom model data supported since 1.14. 
```yaml
items:
  cmd-item:
    item:
      material: DIAMOND
      cmd: 1
```

Also new 1.21.4 modern custom model data is supported. Some examples:
```yaml
items:
  example-item2:
    item:
      material: DIAMOND
      cmd: 5.3 # modern 1.21.4+
  example-item3:
    item:
      material: DIAMOND
      cmd: # modern 1.21.4+
        - 5.3
        - 5.4
  example-item4:
    item:
      material: DIAMOND
      cmd: # modern 1.21.4+
        floats: 5.0 # optional
        flags: true #optional
        strings: "test" #optional
        colors: 0x000000 #optional. Can be also an integer
  example-item5:
    item:
      material: DIAMOND
      cmd: # modern 1.21.4+
        floats:
          - 5.0
          - 5.1
        flags:
          - true
          - false
        strings:
          - "test"
          - "test2"
        colors:
          - 0xff0000 # rgb color representation
          - 0x0000ff
```
Can't give much information on modern one, because there is still not that much information about it right now. But if know what is that you can use it.

## Unbreakable
Simple option that set to false by default. If set to true then the item will be unbreakable.
```yaml
items:
  unbreakable-item:
    item:
      material: GOLDEN_PICKAXE
      unbreakable: true
```

## Enchantments
Enchantments property is a map where key is an enchantment and value is the enchantment`s level. Level restrictions are not being applied to the item, that means you can make a sword with sharpness 50 for instance. Also there is 2 type of enchantments notation. Pre and post 1.13.

1.8-1.12. Values for 1.12 can be found [here](https://jd.papermc.io/paper/1.12/org/bukkit/enchantments/Enchantment.html)
```yaml
items:
  18enchanted-item:
    item:
      material: GOLDEN_SWORD
      enchantments:
        DAMAGE_ALL: 50 # it is sharpness
```
1.13-1.21.4 example:
```yaml
  1214enchanted-item:
    item:
      material: GOLDEN_SWORD
      enchantments:
        minecraft:sharpness: 50
```

### 1.21.4 enchantment values
```
minecraft:aqua_affinity
minecraft:bane_of_arthropods
minecraft:binding_curse
minecraft:blast_protection
minecraft:breach
minecraft:channeling
minecraft:density
minecraft:depth_strider
minecraft:efficiency
minecraft:feather_falling
minecraft:fire_aspect
minecraft:fire_protection
minecraft:flame
minecraft:fortune
minecraft:frost_walker
minecraft:impaling
minecraft:infinity
minecraft:knockback
minecraft:looting
minecraft:loyalty
minecraft:luck_of_the_sea
minecraft:lure
minecraft:mending
minecraft:multishot
minecraft:piercing
minecraft:power
minecraft:projectile_protection
minecraft:protection
minecraft:punch
minecraft:quick_charge
minecraft:respiration
minecraft:riptide
minecraft:sharpness
minecraft:silk_touch
minecraft:smite
minecraft:soul_speed
minecraft:sweeping_edge
minecraft:swift_sneak
minecraft:thorns
minecraft:unbreaking
minecraft:vanishing_curse
minecraft:wind_burst
```
## Item flags
Property to remove some information in lore, like enchantments, unbreakable, attributes, etc.
Example:
```yaml
items:
  flag-item:
    item:
      material: DIAMOND
      enchantments:
        minecraft:luck_of_the_sea: 1 # 1.13+
      item-flags:
      - HIDE_ENCHANTS
```
Possible values:
```
HIDE_ENCHANTS
HIDE_ATTRIBUTES
HIDE_UNBREAKABLE
HIDE_DESTROYS
HIDE_PLACED_ON
HIDE_POTION_EFFECTS
// Since 1.16.2
HIDE_DYE
// Since 1.20
HIDE_ARMOR_TRIM
```

## Attributes
A list of attributes.
Example:
```yaml
items:
  attribute-item:
    item: 
      material: BLAZE_ROD
      attributes:
      - attribute: MAX_HEALTH
        operation: ADD_VALUE
        name: 'attribute name' # optional
        amount: 6
        slot: MAINHAND # Optional. Available since 1.9
```
### Name
Defines name for attribute. If not defined then a generated attribute name will appear.
### Amount
Value of attribute. Can be a floating point number.
### Attribute types
## TODO
Item`s appearance section is not done yet.
<!---




### Operations
### Slots
-->
# Usages
To be done
<!--- 
## Commands format
## Advanced usage format
### Usage cancellation
### Commands
### Cooldown
### Cooldown commands
### Freezetime
### Predicates
-->



# Is ingredient
By default set to false. If set to true then the custom item can be used as an ingredient in recipes.
Example:
```yaml
items:
  ingredient-item:
    item: 
      material: IRON_INGOT
    usage: ...
    is-ingredient: true
  
```
# Can be put in inventory
By default set to false. If true the custom item can be put in inventory.
Example:
```yaml
items:
  storable-item:
    item:
      material: IRON_INGOT
    usage: ...
    can-be-put-in-inventory: true
```
# How to read configuration errors
The errors format is pretty straight forward. It starts from the root property down to the problematic child.
Example error:
```
[SimpleItemGenerator] Error in configuration config.yml
[SimpleItemGenerator] Error in [items]
[SimpleItemGenerator] Error in [error-item]
[SimpleItemGenerator] Error in [item]
[SimpleItemGenerator] Error in [material]
[SimpleItemGenerator] Unknown material GOLDEN_INGOT. Did you mean: [GOLD_INGOT, GOLDEN_BOOTS, IRON_INGOT, GOLDEN_HOE, GOLDEN_CARROT]
SIG>> Configs weren't reloaded. Check console.
```
The error says that problem in items.error-item.item.material property. It says that `error-item` was misconfigured and suggests GOLD_INGOT.
There how the config.yml looks like:
```yaml
items:
  error-item:
    item:
      material: GOLDEN_INGOT # << GOLDEN_INGOT is incorrect, the correct material is GOLD_INGOT
```
