It is possible to reload configuration at runtime by adding the `HotReload` annotation on your object:

```java
@HotReload(period = 1, unit = SECONDS)
public class HotReloadableConfig {

    @SystemProperty("size")
    private int size;

    @DBProperty(configuration = "database.properties", key = "name")
    private String name;

    // getters and setters
}
```

Easy Properties will register a background (daemon) thread that will reload the configuration periodically. You can specify the period and the time unit in the attributes of `@HotReload` annotation.

Note: Hot reloading works for every type of injected properties, not only files.