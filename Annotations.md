## Serialization & Deserialization Annotations

In FusionYAML, there are different annotations (almost just like Gson's) that'll help you customize how `TypeAdapter`s serialize and deserialize objects. 

There are 5 annotations:

1. Expose
2. Exclude
3. OnlyExposed
4. SerializedName
5. YamlAdapter

> Please note that these will only work if the field or object is serialized by ObjectTypeAdapter and not by its own adapter.
> However, you can use reflection to check for these annotations and deal with the fields accordingly.
***

### Expose

This annotation allows you to specify whether this field is exempt from serialization or deserialization or not. Lets say you have a field `foo`, and you want it to be excluded from being serialized. The annotation will look like this:

```java
@Expose(serialization = false, deserialization = true)
// or...
@Expose(serialization = false)
```
What the above annotation is doing is **exposing** the field for deserialization but not for serialization. 

### Exclude

This annotation allows you to exclude a field from being serialized and deserialized to. This is equivalent to:
```java
@Expose(serialization = false, deserialization = false);
```

### OnlyExposed

This annotation allows you to exclude fields that aren't annotated with `@Expose`. The annotation's target is `Type`, meaning that it should be annotated on a class. Lets say you have a class `Foo`:

```java
@OnlyExposed
public class Foo {

  @Expose
  int a = 0;
  int b = 1;

  @Expose
  int c = 2;
```

If you leverage ObjectTypeAdapter to serialize or deserialize the object, only `a` and `c` will be serialized or deserialized.

### SerializedName

This annotation allows you to set the custom name of a field when it is serialized. Lets say you want to rename field `a` to `fieldA`. You'll have to place this annotation above the field:

```java
@SerializedName("fieldA");
int a = 0;
```

When ObjectTypeAdapter is used for serialization, `a` key's name will be `fieldA` instead.

### YamlAdapter

This annotation allows you to set a custom type adapter to a field. The type adapter's serialize and deserialize methods will be invoked. The field's original type adapter will be ignored. Lets say you have a `Map` field named `foo`, you want `MyCustomTypeAdapter` to serialize and deserialize it. You'll have to write the following piece of code:

```java
@YamlAdapter(MyCustomTypeAdapter.class)
Map<String, Integer> foo;
```

Instead of `MapTypeAdapter` being used for serialization and deserialization, `MyCustomTypeAdapter` will be utilized.