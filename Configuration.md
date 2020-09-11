## What is a configuration?

A configuration is a YamlObject wrapper that makes retrieving and writing values easier.
 
> **Please note that this, in no way, is intended to be a replacement for YamlElements. Depending on the user's preferences,
> he/she may decide to use YamlObject or Configuration for data management.**

There are different types of configurations:

1. YamlConfiguration
2. FileConfiguration
3. WebConfiguration
4. ~~ObjectConfiguration~~
***
## YamlConfiguration

YamlConfiguration is an implementation of Configuration. It has a similar function to that of YamlObject: store data and allow them to be modified. You can also easily retrieve data from YamlConfiguration:

```java
byte data = configuration.getByte("a");
String dataB = configuration.getString("b");
int dataC = configuration.getInt("c");
```
Creating an instance of `YamlConfiguration` is easy:
```java
YamlConfiguration config = new YamlConfiguration(yamlObj);
YamlConfiguration config2 = new YamlConfiguration(yamlObj, fusionYaml);
YamlConfiguration empty = new YamlConfiguration(new YamlObject());
```

To convert a `Configuration` to a `YamlObject`, call:
```java
YamlObject obj = config.toYamlObject();
```
And vice versa:
```java
Configuration config = obj.toConfiguration();
```

To set a value to a path:
```java
config.set("a", 3);
config.set("player.X", '.', 2); // sets 2 to the key "X" nested in player. The '.' is the separator
config.set(Arrays.asList("tree", "grove"), 5); // sets 5 to the key "grove" nested in "tree"
```

You can also save a YamlConfiguration to a file:
```java
config.save(file);
```

There are many methods in YamlConfiguration, you can learn more about them [here](https://github.com/FusionYAML/FusionYAML/blob/master/src/main/java/com/github/fusionyaml/configurations/Configuration.java)

## FileConfiguration

A FileConfiguration is a subclass of YamlConfiguration that allows you to manage data with files. Upon creating an object, contents from the file will be extracted and internally converted to a YamlObject. 

To create an instance:
```java
FileConfiguration config = new FileConfiguration(file);
// or...
FileConfiguration config2 = new FileConfiguration(file, fusionYAML);
```

Since FileConfiguration is a subclass of YamlConfiguration, you can leverage its methods. You can reload a FileConfiguration by calling its `reload()` function. You can also call `save()` without passing in the file object.

**Example:**
```java
FileConfiguration config = new FileConfiguration(file);
config.set("name", "X");
config.set("age", (100 - 31));
config.set("blablabla", value);
config.save(); // saves the config
```

## WebConfiguration

A WebConfiguration downloads contents from a particular URL then allows you to internally modify it. This class is also a subclass of YamlConfiguration. To create an instance:

```java 
WebConfiguration config = new WebConfiguration(url);
WebConfiguration config2 = new WebConfiguration(url, fusionYAML);
```

You can reload the configuration by calling `synchronize()`, which will re-download contents again.

**Example:**
```java
WebConfiguration config = new WebConfiguration(url);
config.set("a", 3);
config.set("d", false);
config.save(file); // saves the web config to a file
```

## ObjectConfiguration

**Note:** ObjectConfiguration has been deprecated since there is no use for the configuration. ObjectConfiguration is a class that stores 1 serialized object. However, now YamlConfiguration automatically serializes any object passed in. Information about serialization and deserialization are out of the scope of this page and can be viewed [here](https://github.com/FusionYAML/FusionYAML/wiki/Serialization-and-Deserialization)
