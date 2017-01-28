# Why?

Many contributor commit code from many area around the whole world and they use all kind of OS. So we need a consistent coding style.

# Common Code Style
* Max character per-line is 100.
* Indent is 2.
* License header must in every file.
# Language

## document
* Do not add prefix doller in the bash code block.

## java
* package comment
New a java class file named 'package-info.java', what you can write a package description here.
* class comment
```java
/**
 * What type of netty channel to use. {@link #NIO} and {@link #EPOLL} are supported currently.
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
## jsp

## javascript

## properties

## xml

## proto

## thrift

## shell 