## Creating a custom type adapter

Creating a custom type adapter is simple if you understand the concepts behind serialization and deserialization well. TypeAdapter is a class with two abstract methods `serialize` and `deserialize`.
***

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

To create a TypeAdapter, you'll have to create a class extending `TypeAdapter`, which is a generified abstract class:
```java
public class PersonTypeAdapter extends TypeAdapter<Person>
```

You'll have to override `serialize` and `deserialize` methods. Because `TypeAdapter`'s constructor requires a `FusionYAML` object (this is because all built-in type adapters do so), you'll have to pass in a FusionYAML object to the super constructor. Lets create a constructor:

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