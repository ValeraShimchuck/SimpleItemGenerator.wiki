# How to import to your build system
You can import the plugin's api from maven central repository
## Maven
```xml
<dependency>
    <groupId>io.github.valerashimchuck</groupId>
    <artifactId>simpleitemgenerator-api</artifactId>
    <version>1.10.0</version>
    <scope>compile</scope>
</dependency>
```
## Gradle
```
compileOnly("io.github.valerashimchuck:simpleitemgenerator-api:1.10.0")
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

## Plugin enable events and callbacks
Because of SimpleItemGenerator's support of HeadDatabase, it waits for HeadDatabase to load its database and then boots itself up, this happens after server is considered enabled(after `Done` message).
So you have several options for hooking when SimpleItemGenerator is fully enabled.

### SimpleItemGeneratorLoadEvent
You can listen to this bukkit event like you do with the other bukkit events:
```java
public class ExampleListener implements Listener {
    
    @EventHandler
    private void onSIGLoad(SimpleItemGeneratorLoadEvent event) {
        
    }
    
}
```

### SimpleItemGeneratorReloadEvent
It runs only when the plugin is reloaded with command. It is not run when plugin boots.
```java
public class ExampleListener implements Listener {
    
    @EventHandler
    private void onSIGReload(SimpleItemGeneratorReloadEvent event) {
        
    }
    
}
```
### Load callback
If you need a more simple way to hook into SIG when it's fully loaded, then you can try `SimpleItemGenerator.onInit`.
```java
SimpleItemGenerator.onInit(simpleItemGenerator -> {
    boolean checkingSomething = simpleItemGenerator.hasKey("your_namespace:your_item_key");
});
```

### Load future
If you need a flexible way of hooking into SIG, then you can use `SimpleItemGenerator.loadFuture()` that will return java's CompletableFuture.
```java
SimpleItemGenerator.loadFuture().thenAccept(simpleItemGenerator -> {
    boolean checkingSomething = simpleItemGenerator.hasKey("your_namespace:your_item_key");
});
```

