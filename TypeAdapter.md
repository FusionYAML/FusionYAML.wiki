## What is a TypeAdapter?

Think of it like a bridge. On one end there's a java object, and on the other end, there's a YamlElement. 
![](https://github.com/FusionYAML/FusionYAML/blob/master/wiki-img-1.png)

The TypeAdapter does the **serialization** (conversion from a java object to a YamlElement) and the **deserialization** (conversion from a YamlElement to a java obejct).

There are built-in type adapters, one of them is the `PrimitiveTypeAdapter`, which is responsible for the serialization and the deserialization of yaml primitives. TypeAdapter is an abstract class, which is the superclass of `PrimitiveTypeAdapter`. It has two methods you should override: the `serialize` and the `deserialize` method. Lets, as an example, take a look at `PrimitiveTypeAdapter`'s `serialize` and `deserialize` methods:

### Sample Serialize Method

```java
    @Override
    public YamlElement serialize(Object obj, Type type) {
        if (obj not primtive nor a string)
            throw new YamlSerializationException(obj + " is not of primitive or string data type");
        return new YamlPrimitive(obj);
    }
```

It may seem complicated, but it's not. In the serialize method, you can see that there's a check - this tests whether if the object is a java primitive or a java string (since YamlPrimtive represents a java primitive or a string). If indeed the object is a primitive or a string, `YamlPrimtive` is returned containing the value of `obj`.

### Sample Deserialize Method

```java
    @Override
    public Object deserialize(YamlElement element, Type type) {
        YamlPrimitive primitive = element.getAsYamlPrimitive();
        Type t = TypeToken.of(type).getRawType();
        if (t.equals(Boolean.class) || t.equals(boolean.class)) return primitive.getAsBoolean();
        if (t.equals(Character.class) || t.equals(char.class)) return primitive.getAsChar();
        if (t.equals(String.class)) return primitive.getAsString();
        if (t.equals(Number.class)) return primitive.getAsNumber();
        return element.getAsYamlPrimitive().getValue();
    }
```

Here, you can see that there are lazy checks. If the `type` passed in is a boolean, then a `boolean` is returned and so on. Here, you can see that a `YamlElement` is converted to an `Object`, which is what deserialization is all about.

## Built-in TypeAdapters

It is important to understand different built-in `TypeAdapter`s in order to understand how do objects get serialized/deserialized. Lets say you have a List and you want to serialize it. `CollectionTypeAdapter` will be the appropriate type adapter and will serialize the list. 

If you want to serialize (or deserialize) an object of class `Foo`, `FusionYAML` will have to look for an appropriate type adapters. If there aren't any, then the fallback will be the `ObjectTypeAdapter`. Please note that `ObjectTypeAdapter`s can't serialize classes that are abstract.

| TypeAdapter | Function |
| ------------| ---------|
| PrimitiveTypeAdapter | Serializes & Deserializes primitives and strings |
| ArrayTypeAdapter | Serializes & Deserializes arrays (YAML arrays -> java arrays and vice versa) |
| CollectionTypeAdapter | Serializes & Deserializes arrays (YAML arrays -> java collections and vice versa) |
| DateTypeAdapter | Serializes & Deserializes dates |
| EnumTypeAdapter | Serializes & Deserializes enum constants |
| MapTypeAdapter  | Serializes & Deserializes maps |
| ObjectTypeAdapter | Serializes & Deserializes objects |