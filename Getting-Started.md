### Prerequisite

Easy Props requires a Java 1.7+ runtime.

### Build instructions

To build Easy Props from sources, you need to have git and maven installed and set up.

Please follow these instructions :

```
$>git clone https://github.com/j-easy/easy-props.git
$>cd easy-props
$>mvn install
```

### How to use Easy Props ?

Easy Props is a single jar file with no dependencies. You have to add the jar file `easy-props-2.0.0.jar` to your application's classpath.

If you use maven, you should add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>org.jeasy</groupId>
    <artifactId>easy-props</artifactId>
    <version>2.0.1</version>
</dependency>
```

### Using snapshot version

In order to use current snapshot version `2.1.0-SNAPSHOT`, you need to add the following maven repository in your pom.xml:

```xml
<repository>
    <id>ossrh</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</repository>
```