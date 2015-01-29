### Prerequisite

Projector requires a Java 1.5+ runtime.

### Build instructions

To build Projector from sources, you need to have git and maven installed and set up.

Please follow these instructions :

`$>git clone https://github.com/benas/projector.git`

`$>mvn install`

The core Projector's jar file `projector-1.1.0.jar` will be generated in the `target` folder

### How to use Projector

Projector is a single jar file with no dependencies. You have to add the jar file `projector-1.1.0.jar` to your application's classpath.

If you use maven, you should add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.benas</groupId>
    <artifactId>projector</artifactId>
    <version>1.1.0</version>
</dependency>
```