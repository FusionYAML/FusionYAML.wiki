## What is a YamlElement?

A YamlElement is basically anything that has a value. The number 5 is a YamlElement. A string with value "abcd" is a YamlElement. The boolean value true is a YamlElement. Think of them as a wrapper for these values that represent something. There are different types of YamlElements:

1. YamlPrimitive (which represents a primitive value)
2. YamlArray (represents an array and list) 
3. YamlNull (which represents a null value) 
3. YamlObject (an element which stores YamlElement(s))

## YamlPrimitive

A YamlPrimitive is an implementation of the YamlElement interface which represents these values:

1. String
2. Numbers 
   1. Integer
   2. Double
   3. Float
   4. Byte
   5. Long
   6. Short
3. Boolean
4. Characters

You can create an instance and pass in a primitive value or a string:
```java
YamlPrimitive primitive = new YamlPrimitive("abcd");
```

You can retrieve it as a string by calling:

```java
String str = primitive.getAsString();
```

You can retrieve it as an integer by calling:

```java
int i = primitive.getAsInt(); // may throw an exception if it represents a string
```

... etc

## YamlArray

A YamlArray represents a collection and an array that stores YamlElements. This class implements Iterable<YamlElement>, which means that you can loop through the elements in an enhanced for loop. You can add or remove elements by calling the add or remove methods, respectively.


**Example:**
```java
YamlArray array = new YamlArray(); // or YamlArray array = new YamlArray(list);
array.add(new YamlPrimitive("a")); // or array.add("a");
array.add(new YamlPrimitive(false)); // or array.add(false);
``` 

The above is equivalent to:
```yaml
(key here):
  - a
  - false

// and...
(key here): ["a", false]
```

```java

You can iterate over the array's values:
```java
for (YamlElement element : array) {
  // code here...
}
```

## YamlNull

A YamlNull represents a `null` value - that's it. You can't create an instance of YamlNull (just like how you can't create an instance of `null`). To get the YamlNull element, simply call:

```java
YamlNull.NULL.
```

"NULL" is a public static field that returns YamlNull, so comparing yamlNull1 == yamlNull2 will return true.

## YamlObject

A YamlObject includes different yaml elements. _Is it any different from YamlArray, which also stores different yaml elements?_ Yes, there are differences. Think YamlObject as being a normal java object. A normal java object can store different elements, and it may also store another java object - which means that the stored java object is nested. As for YamlArray, it can be compared to a simple lists.

A YamlObject contains key-value pairs. For example, the following yaml text can be thought of a YamlObject that contains a key named "path" and a YamlPrimitive value named "value":

```yaml
path: value
```

The YamlObject may also include a nested YamlObject, which may look similar to the following:

```yaml
path:
  nested: value
```

You can create a YamlObject variable by doing the following:
```java
YamlObject obj2 = new YamlObject(); 
```

To add values to the YamlObject, you can take a look at the set functions. For example, YamlObject#set("path", 4) will assign `4` to the key `path`. If there is a key with the same name, it'll be modified and set to be equivalent to `4`.
> Note: You can pass null as the value. Depending on the `excludeNullValues` property set in FusionYAML.Builder, the key-value pair may or may not be 
> removed. To guarantee the removal of a key-value pair, you can utilize the remove methods

**Example**
```java
YamlObject object = new YamlObject();
object.set("name", new YamlPrimitive("Bob")); // or set("name", "Bob")
object.set("age", new YamlPrimitive(7)); // or set("age", 7)
object.set("tall", new YamlPrimitive(false)); // or set("tall", false)
String str = fusionYAML.toYAML(object);
```
Prints:
```yaml
name: Bob
age: 7
tall: false
```