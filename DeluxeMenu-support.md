# Support status
- [x] Implemented support in a DM fork
- [x] PR is accepted and merged
- [x] Contains in official dev-builds(should be available in build 197 or above) https://ci.extendedclip.com/job/DeluxeMenus/
- [ ] Published at spigot (should be available since DM version 1.14.1) https://www.spigotmc.org/resources/deluxemenus.11734/

You can obtain a build with SIG support from my discord [here](https://discord.com/channels/1319626198053163099/1319636985475895347/1342866155869835366). Or from official dev builds [here](https://ci.extendedclip.com/job/DeluxeMenus/)(since build 197).

# Examples

## How to get SIG item rendered in a DM menu:

DM menu config:
```yaml
open_command: basicsmenu
size: 9
menu_title: 'Basics Menu'
items:
  'teststone':
    material: STONE
    slot: 0
    display_name: "&aThis is a special stone"
    lore:
      - "&aTest1"
      - "&cTest2"
      - "&eTest3"
  'sig-item':
    material: sig-item0 
    slot: 1
    lore_append_mode: BOTTOM # Appends lore to the end of original item's lore. Optional
    lore: 
      - "&aTest4"

```

SIG config:
```yaml
items:
  item0:
    item:
      material: IRON_INGOT
      name: '<gold>I am a SIG item'
      lore:
      - '<gold>Sig lore'
```
