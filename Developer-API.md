# How to import to your build system
You can import the plugin's api from maven central repository
## Maven
```xml
<dependency>
    <groupId>io.github.valerashimchuck</groupId>
    <artifactId>simpleitemgenerator-api</artifactId>
    <version>1.5.0</version>
    <scope>compile</scope>
</dependency>
```
## Gradle
```
compileOnly("io.github.valerashimchuck:simpleitemgenerator-api:1.5.0")
```

## Add dependency to your plugin.yml
```yaml
name: YourPlugin
version: ...
main: ...
depend:
  - SimpleItemGenerator
  - ...
```

# Usage
## Check whether an item exists
```java
boolean itemExists = SimpleItemGenerator.get().hasKey("test-item");
```

SimpleItemGenerator's config.yml:
```yaml
items:
  test-item: 
    material: STICK
    name: '<red>Custom name'
```

## Baking an item
```java
Player player = ...; // obtaining a player from somewhere in bukkit
Optional<ItemStack> resultOpt = SimpleItemGenerator.get().bakeItem("test-item", player); // also player can be null
ItemStack item = resultOpt.orElse(null); // get item or null
ItemStack item2 = resultOpt.get(); // get item or an error will be thrown
```


SimpleItemGenerator's config.yml:
```yaml
items:
  test-item: 
    material: STICK
    name: '<red>Custom name'
```

## Getting custom item key from an ItemStack

```java
ItemStack item = ...; // getting item somewhere
Optional<String> optKey = SimpleItemGenerator.get().getCustomItemKey(item);
String keyOrNull = optKey.orElse(null); // get or null
String key = optKey.get(); // get or an error will be thrown
```

## Testifying whether an item is an SIG's custom item

```java
ItemStack item = ...; // getting item somewhere
boolean result = SimpleItemGenerator.get().isCustomItem(item); // true if the item is an SIG's custom item
```

## Updating a custom item
If you are using SIG within packet-menus you can update the item manually
```java
Player player = ...;
ItemStack item = ...; // An item obtained from some packet-environment space
boolean result = SimpleItemGenerator.get().updateItem(item, player) // if item is an SIG's custom item then the item will be update and result will be true, otherwise false
```

