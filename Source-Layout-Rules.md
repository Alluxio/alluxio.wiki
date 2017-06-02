# Why?

Many contributor commit code from many area around the whole world and they use all kind of OS. So we need a consistent source layout rules.

You can use checkstyle to check you code style before you commit your code.
```shell
mvn checkstyle:checkstyle
```

# Common source layout rules
* Max character per-line is 100.
* Indent is 2.
* License header must in every file.


# Language

## document


## shell script
* Use double quotes in path in shell scripts to avoid spaces in path.

## java
* If you want to avoid accidental subclass extension, mark a class `final`.

* package comment
New a java class file named 'package-info.java', what you can write a package description here.
* class comment
```java
/**
 * What type of netty channel to use. {@link #NIO} and {@link #EPOLL} are supported currently.
 */
```

* Constructor comment
```java
/**
 * Creates a new instance of {@link XXX}.
 */
```

* Function comment

```java
/**
   * Returns the {@link BlockInfo} for a block id.
   *
   * @param blockId the block id to get the BlockInfo for
   * @return the {@link BlockInfo}
   * @throws AlluxioException if an Alluxio error occurs
   * @throws IOException if an I/O error occurs
   */
  BlockInfo getBlockInfo(final long blockId) throws AlluxioException, IOException;
```

* 'package' should be separated from previous statement.

* Class should define a constructor.

* Member name must match pattern '^m[A-Z][a-zA-Z0-9]*$'.

* Forbidden to use keyword this when it is not necessary.

* After import group must give a blank line.

* Using the '.*' form of import should be avoided.

* Line is longer than 100 characters.

* 'if' and 'else' construct must use '{}'s.

* 'if' and 'else' must followed by whitespace.

* Forbidden to have extra newline.

* After https://alluxio.atlassian.net/browse/ALLUXIO-1819, we never use Lists.newArrayList, Maps.newHashMap, etc, preferring to use the Java 7 diamond operator.

* @Test method names end with "Test"

* The tests for file AbcDef go in "AbcDefTest"

* Test javadoc doesn't require exceptions.

* Mark classes which aren't intended for extension as final

* some util/conventions in Alluxio code base, including how to write integration tests (those resources, temp dir), how to access private members and etc

* Thrift types should be immediately converted to wire types for internal use

* Comments start with a capital letter and end with a period: // This is a comment.

## jsp

## javascript

## properties

## xml

## proto

## thrift 