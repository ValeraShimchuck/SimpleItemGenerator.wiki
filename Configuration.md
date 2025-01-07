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
## TODO
Item`s appearance section is not done yet.
<!---
## Custom Model Data
## Unbreakable
## Enchantments
## Item flags
## Attributes
### Name
### Amount
### Attribute types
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
