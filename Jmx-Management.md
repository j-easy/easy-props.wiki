You can make your configuration object manageable at runtime via JMX by adding the `@Manageable` annotation:

```java
@Manageable(name = "myConfig")
public class ManageableConfig implements ManageableConfigMBean {

    @SystemProperty(value = "size")
    private int size;

    // getters and setters
}
```

Easy Properties will automatically register an `MBean` for your configuration object. In the previous example, the object will be exposed via JMX under the name `io.github.benas.easyproperties:name=myConfig`.

The object must be JMX compliant (either by adding the `@MXBean` annotation or by implementing a management interface). Please refer to [JMX documentation](https://docs.oracle.com/javase/tutorial/jmx/) for more details on JMX compliant objects.

In the previous example, we made the `ManageableConfig` class JMX compliant by implementing the management interface `ManageableConfigMBean`:

```java
public interface ManageableConfigMBean {

    int getSize();

    void setSize(int size);
}
```

This will allow the `size` property to be changed at runtime with any JMX client.