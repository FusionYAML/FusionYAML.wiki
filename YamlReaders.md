## What are YamlReaders?

**YamlReader** is an abstract java class that implements and *java.io.AutoCloseable* (to allow try-with-resources). In most cases, users won't need to come across this class (because users can use the FusionYAML class to load yaml instead). The **YamlReader** class uses BufferedReader to read stuff with a buffer ranging from 4096 to 524288 (depending on the size).

> The FusionYAML class and Configuration classes use **YamlReader**s to read YAML. 

On its own, the abstract class **YamlReader** are almost useless because it doesn't read documents. Instead, it relies on the subclasses (such as DocumentReader) to read the document. There are four different type of **YamlReader**s:
* DocumentReader
* MultiDocumentReader
* ElementReader
* CommentReader

### DocumentReader

*Let me make a guess. A document reader reads a document.* Correct! This class contains the `readDocument()` method. What it essentially does is that it reads the whole input and then uses [SnakeYAML](http://www.snakeyaml.org/) to parse the YAML and convert it to a java object (a YamlElement). If you want to read the whole document, do not call any `read` method in the class. *Why?* Because the library will start reading from the character after the last read. And if there aren't any, an exception will be thrown.
One disadvantage of this, is that it can't read more than one document. If there are more than one document being attempted to load, a YamlParseFailedException may be thrown. Luckily, you can leverage the **MultiDocumentReader**, which can read multiple documents and return them as a list.

### MultiDocumentReader

A **MultiDocumentReader** reads multiple documents and return them as an **Iterable of YamlElement** upon calling `readDocuments()`. Just like the **DocumentReader**, it is advisable to not call any `read` method, because it may cause the issues we've discussed about.

### ElementReader

An element reader reads an element a time. Lets say you have this in your YAML file:
```yaml
name: Jack
age: 16
friends:
  - FriendA
  - FriendB
```
Create an instance of element reader using try-with-resources (recommended)
```java
try (ElementReader reader = new ElementReader(yaml)) {
  // todo add code
}
```
To 'read' the next element, you can call `nextElement()`:
```java
try (ElementReader reader = new ElementReader(yaml)) {
  YamlElement element;
  while ((element = reader.nextElement) != null) {
    // do anything with element
  }
}
```
Calling the method first time will return a YamlObject containing `name: Jack`. Second time will yield a YamlObject equivalent to `age: 16` ... and so on.
### CommentReader

**Note:** The comment reader is somewhat unpredictable. If there are any '#' signs used in the strings (or anything), the comment reader will treat it as a comment.

Reading comments are simple. All you need is an instance of CommentReader, because the comment reader is written in the class:
```java
try (CommentReader reader = new CommentReader(yaml)) {
 while ((cmt = reader.nextComment()) != null)
         System.out.println("Comment: " + cmt);
}
```

### Creating your own YamlReader

Creating a YamlReader is totally possible. All you do is extend YamlReader and ...*you're done.* If you want to overload how the document reader reads single documents, then extend DocumentReader. Or if you want to overload how the multidocument reader reads documents, then extend MultiDocumentReader.