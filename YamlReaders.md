## What are YamlReaders?

**YamlReader** is an abstract java class that extends *java.io.Reader* and *java.io.AutoCloseable* (to allow try-with-resources). In most cases, users won't need to come across this class (because users can use the FusionYAML class to load yaml instead). The **YamlReader** class uses BufferedReader to read stuff with a buffer ranging from 4096 to 524288 (depending on the size).

> **Fun Fact:** The FusionYAML class and Configuration classes use **YamlReader**s to read YAML. 

On its own, the abstract class **YamlReader** are almost useless because it doesn't read documents. Instead, it relies on the subclasses (such as DocumentReader) to read the document. There are two different type of **YamlReader**s:
* DocumentReader
* MultiDocumentReader

### DocumentReader

*Let me make a guess. A document reader reads a document.* Correct! This class contains the `readDocument()` method. What it essentially does is that it reads the whole input and then uses [SnakeYAML](http://www.snakeyaml.org/) to parse the YAML and convert it to a java object (a YamlElement). If you want to read the whole document, do not call any `read` method in the class. *Why?* Because the library will start reading from the character after the last read. And if there aren't any, an exception will be thrown.
One disadvantage of this, is that it can't read more than one document. If there are more than one document being attempted to load, a YamlParseFailedException may be thrown. Luckily, you can leverage the **MultiDocumentReader**, which can read multiple documents and return them as a list.

### MultiDocumentReader

A **MultiDocumentReader** reads multiple documents and return them as an **Iterable of YamlElement** upon calling `readDocuments()`. Just like the **DocumentReader**, it is advisable to not call any `read` method, because it may cause the issues we've discussed about.

### Using a YamlReader to read comments

**Note:** The comment reader is somewhat unpredictable. If there are any '#' signs used in the strings (or anything), the comment reader will treat it as a comment.

Reading comments are simple. All you need is *any* instance of YamlReader, because the comment reader is written in the class:
```java
List<String> commentsList = new ArrayList<>();
try (DocumentReader reader = new DocumentReader(yaml)) {
 String cmt;
 while ((cmt = reader.nextComment()) != null)
         commentsList.add(cmt);
}
```

### Creating your own YamlReader

Creating a YamlReader is totally possible. All you do is extend YamlReader and ...*you're done.* If you want to overload how the document reader reads single documents, then extend DocumentReader. Or if you want to overload how the multidocument reader reads documents, then extend MultiDocumentReader.