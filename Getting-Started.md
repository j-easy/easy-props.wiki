### Prerequisite

ADP4J requires a Java 1.5+ runtime.

### Build instructions

To build ADP4J from sources, you need to have git and maven installed and set up.

Please follow these instructions :

`$>git clone https://github.com/benas/adp4j.git`

`$>mvn package`

The core ADP4J jar `adp4j-1.0.0.jar` will be generated in the `target` folder

### How to use ADP4J

ADP4J is a single jar file with no dependencies. You have to add the jar file `adp4j-1.0.0.jar` to your application's classpath.

If you use maven, you should add the following dependency to your pom.xml :

```xml
<dependency>
    <groupId>io.github.benas</groupId>
    <artifactId>adp4j</artifactId>
    <version>1.0.0</version>
</dependency>
```