### Prerequisite

Easy Properties requires a Java 1.7+ runtime.

### Build instructions

To build Easy Properties from sources, you need to have git and maven installed and set up.

Please follow these instructions :

```
$>git clone https://github.com/benas/easy-properties.git
$>cd easy-properties
$>mvn install
```

The core Easy Properties jar file `easy-properties-1.2.0.jar` will be generated in the `target` folder

### How to use Easy Properties

Easy Properties is a single jar file with no dependencies. You have to add the jar file `easy-properties-1.2.0.jar` to your application's classpath.

If you use maven, you should add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.benas</groupId>
    <artifactId>easy-properties</artifactId>
    <version>1.2.0</version>
</dependency>
```