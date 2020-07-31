## What is a TypeAdapter?

Think of it like a bridge. On one end there's a java object, and on the other end, there's a YamlElement. 
![](https://github.com/FusionYAML/FusionYAML/blob/master/wiki-img-1.png)

The TypeAdapter does the **serialization** (conversion from a java object to a YamlElement) and the **deserialization** (conversion from a YamlElement to a java obejct).

There are built-in type adapters, one of them is the `PrimitiveTypeAdapter`, which is responsible for the serialization and the deserialization of yaml primitives. TypeAdapter is an abstract class, which is the superclass of `PrimitiveTypeAdapter`. It has too methods you should override: the `serialize` and the `deserialize` method. Lets, as an example, take a look at `PrimitiveTypeAdapter`'s `serialize` and `deserialize` methods:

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

## Creating a custom type adapter

Lets suppose you want to create a custom type adapter. You have an interface `Person`:

```java
public interface Person {

    String getName();
    String getCity();
    int getAge();

}
```

... and an implementation `PersonImpl`
```java
public class PersonImpl implements Person {

    private String name, city;
    private int age;
        
    public PersonImpl(String name, String city, int age)
    { this.name = name; this.city = city; this.age = age; }
    
    @Override
    public String getName() { return name; }
    @Override
    public String getCity() { return city; }
    @Override
    public int getAge() { return age; }
}
```

To create a TypeAdapter, you'll have to create a class extending `TypeAdapter`, which is a generic type:
```java
public class PersonTypeAdapter extends TypeAdapter<Person>
```

You'll have to override `serialize` and `deserialize` methods. Because `TypeAdapter`'s constructor requires a `FusionYAML` object (this is because all built-in type adapters do so), you'll have to pass in a FusionYAML to super. Lets create a constructor:

```java
public PersonTypeAdapter() {
    super(new FusionYAML()); // pass in a new fusion yaml object or null because we won't need a FusionYAML object
}
```

Now, lets create our `serialize` method:

```java
@Override
public YamlElement serialize(Person obj, Type type) {
    String name = obj.getName();
    String city = obj.getCity();
    int age = obj.getAge();
    YamlObject object = new YamlObject();
    object.set("name", name);
    object.set("city", city);
    object.set("age", age);
    return object;
}
```
This is how we want to convert a `Person` object to a `YamlElement` - creating a new YamlObject with values equal to that of `Person`'s values. If necessary, you can create a YamlPrimtive or a YamlArray instead. 

After creating a serialize method, lets create a deserialize method:
```java
@Override
public Person deserialize(YamlElement element, Type type) {
     YamlObject object = element.getAsYamlObject(); // serializing a Person yields a YamlObject
     String name = object.get("name").getAsString();
     String city = object.get("city").getAsString();
     int age = object.get("age").getAsInt();
     return new PersonImpl(name, city, age);
}
```

After creating the PersonTypeAdapter, don't forget to register it while building a FusionYAML object:
```java
FusionYAML yaml = new FusionYAML.Builder()
                .addTypeAdapter(new PersonTypeAdapter(), Person.class)
                .build();
```