# FusionYAML Object

## What does the FusionYAML class do?

The FusionYAML class has many features that are similar to that of its counterpart (the Gson class). There are functions that would parse YAML and serialize or deserialize **YamlElements** (classes that represent objects). Additionally, you can load YAML with JSON. In short, a FusionYAML object does the loading that would allow developers to access the elements virtually and to modify them. The modified YAML can be dumped again.

## Creating a FusionYAML object

Prior to FusionYAML 2, you can create a FusionYAML object by:

```java
FusionYAML yaml = new FusionYAMLBuilder().build();
```
> Note: FusionYAMLBuilder is deprecated now. If you don't want to customize the FusionYAML object,
> you can use FusionYAML's empty constructor

After FusionYAML 2, however, a FusionYAML object can be created by using FusionYAML.Builder():

```java
FusionYAML yaml = new FusionYAML.Builder().build();
```
> Again, as aforementioned, you can also create an empty FusionYAML object by using FusionYAML's empty
> constructor.

## Loading/Parsing YAML

In the FusionYAML object itself, there are functions that enable you to load YAML. Functions such as fromJSON or fromYAML can be utilized to read JSON or YAML and convert it to a YamlObject (a class representative of a key-value pair, which may or may not contain a nested YamlObject and so on).

**Examples:**
```java
YamlObject obj = fYaml.fromYAML(yamlString); // loads yaml from string
YamlObject obj2 = fYaml.fromJSON(jsonString); // loads yaml from json
YamlObject obj3 = fYaml.fromYAML(reader); // loads yaml from a reader
YamlObject obj4 = fYaml.fromJSON(jsonObject); // loads yaml from a json object 
```

Now, after loading yaml, you can modify the YamlObject and then dump them. You can leverage toYAML or toJSON functions to dump to yaml or json, respectively. 

**Examples:**
```java
String str = fYaml.toYAML(yamlObject); // dumps a yaml object
String json = fYaml.toJSON(yamlObject, new Gson()); // dumps a yaml object
```

### Please make sure to check [the FusionYAML class](https://github.com/FusionYAML/FusionYAML/blob/master/src/main/java/com/github/fusionyaml/FusionYAML.java) to kearn more about toYAML/toJSON functions and fromYAML/fromJSON functions, as well as other functions.

## Customizing FusionYAML using a builder

There are functions within FusionYAML.Builder that would allow you to customize the FusionYAML object. Many of the options can be found in [SnakeYAML's DumperOptions class](https://www.javadoc.io/doc/org.yaml/snakeyaml/1.19/org/yaml/snakeyaml/DumperOptions.html) with some additions. Here are all the functions within FusionYAML.Builder:

| Method   | Function | 
| -------- | -------- |
| addTypeAdapter(TypeAdapter<?> adapter, Type type) | Adds a type adapter with the type given |
| addTypeAdapterIfNotExists(TypeAdapter<?> adapter, Type type) | Adds a type adapter if it isn't added with the type given |
| onlyExposed(boolean onlyExposed) | If true is passed in, the FusionYAML object will only serialize/deserialize fields annotated with @Exposed |
| enumNameMentioned(boolean onlyEnumNameMentioned) | If true is passed in, EnumTypeAdapter would omit the path of the enum and only include its name during serialization |
| excludeNullValues(boolean excl) | If true is passed in, null values would cause the key-value pair (in YamlObjects and configurations) to be removed |
| canonical(boolean canonical) | If true is passed in, the dumped YAML will be canonical |
| preserveComments(boolean preserve) | If true is passed in, comments will be preserved, though it may be displaced |
| allowUnicode(boolean allowUnicode) | If true is passed in, unicode values will be allowed and will not be excluded or converted to binary |
| prettyFlow(boolean prettyFlow) | If true is passed in, the dumped YAML will be prettified. This only works if the FlowStyle is set to FLOW |
| splitLinesOverWidth(boolean splitLines) | If true is passed in, lines and comments exceeding a certain width will be split to allow readability |
| allowDocStartAndEnd(boolean docStartAndEnd) | If true is passed in, the dumped YAML text will incorporate the document start and end indicators |
| indent(int indent) | Sets the default indent |
| width(int width) | Sets the maximum preferred width |
| maxKeyLength(int maxKeyLength) | Sets the maximum key length |
| timezone(TimeZone timeZone) | Sets the default time zone (useful for serializing / deserializing dates) |
| scalarStyle(DumperOptions.ScalarStyle scalarStyle) | Sets the default scalar style |
| version(DumperOptions.Version version) | Sets the YAML version |
| linebreak(DumperOptions.LineBreak lineBreak) | Sets the default LineBreak |
| nonPrintableStyle(DumperOptions.NonPrintableStyle nonPrintableStyle) | Sets the default non printable style |
| flowStyle(DumperOptions.FlowStyle flowStyle) | Sets the default FlowStyle |
| build() | Builds a FusionYAML object |