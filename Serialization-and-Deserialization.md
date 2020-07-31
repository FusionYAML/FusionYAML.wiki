## What is Serialization and Deserialization?

Serialization is the process of converting a normal java object to a YamlElement. For example, if you were to serialize integer `4`, you'd have to create a YamlPrimitive with a value of `4`. Serialization allows you to be able to store java objects in yaml format and retrieving them again. To retrieve java objects (convert YamlElements to java objects), you'd have to deserialize - a process opposite of serialization: converting a YamlElement to a java object.

Here's a figure that might help you:
![Serialization and Deserialization figure](https://github.com/FusionYAML/FusionYAML/blob/master/wiki-img-1.png)