## What is Serialization and Deserialization?

Serialization is the process of converting a normal java object to a YamlElement. For example, if you were to serialize integer `4`, you'd have to create a YamlPrimitive with a value of `4`. Serialization allows you to be able to store java objects in yaml format and retrieving them again. To retrieve java objects (convert YamlElements to java objects), you'd have to deserialize - a process opposite of serialization: converting a YamlElement to a java object.

Here's a figure that might help you:
![Serialization and Deserialization figure](https://github.com/FusionYAML/FusionYAML/blob/master/wiki-img-1.png)

## Builder Properties

> Please make sure to read the following before reading this section: [TypeAdapter](https://github.com/FusionYAML/FusionYAML/wiki/TypeAdapter), [Custom TypeAdapters](https://github.com/FusionYAML/FusionYAML/wiki/Creating-a-Custom-TypeAdapter), and [Annotations](https://github.com/FusionYAML/FusionYAML/wiki/Annotations)

In FusionYAML.Builder, there are two customizable options relevant to serialization and deserialization. Below are the methods that are relevant to serialization and deserialization. 

| Method in FusionYAML.Builder | Function |
| ---------------------------- | ---------|
|`onlyExposed(boolean onlyExposed)`| If true is passed in, only fields annotated with @Exposed will be serialized and deserialized |
|`enumNameMentioned(boolean onlyEnumNameMentioned)`| If true is passed in, serialized enum constants will be a string with only its name (for example, an enum constant `APPLE` will be serialized to a string "APPLE"). Otherwise, the serialized enum constant will be a path to the constant (for example, an enum constant in `Fruits` called `APPLE` in a package called `food` will be serialized to a string "food.Fruits.APPLE") |
