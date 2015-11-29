With Easy Properties, you can write your own annotations to load configuration properties from a custom location. The following steps describe how to create your own annotation and how to use it with Easy Properties.

### Create custom annotation

First, you need to create your annotation with all the necessary information about where to load properties, which property to load, etc. You can specify these parameters using public methods in your annotation's interface. You can see how the built-in annotations are defined in the `io.github.benas.easyproperties.annotations` package.

### Implement the AnnotationProcessor interface

The `AnnotationProcessor` interface allows you to specify how to process your annotation to load all the necessary parameters specified by the user.

The following is the definition of this interface:

```java
public interface AnnotationProcessor<T extends Annotation> {

    /**
    * Process an annotation of type T to be introspected by Easy Properties.
    *
    * @param annotation the annotation to process.
    * @param field the annotated field.
    * @param object the object being configured.
    * @throws Exception thrown if an exception occurs during annotation processing
    */
    void processAnnotation(T annotation, Field field, Object object) throws Exception;

}
```

You can see some examples of how the built-in annotations are processed in the `io.github.benas.easyproperties.processors` package.

### Register the annotation processor within Easy Properties

To register your custom annotation processor within Easy Properties, you can use the `PropertiesInjectorBuilder` API as follows:

```java
//Instantiate a properties injector and register custom annotation processor
    PropertiesInjector propertiesInjector = new PropertiesInjectorBuilder()
    .registerAnnotationProcessor(MyAnnotation.class, new myAnnotationProcessor())
    .build();
```

Now you can annotate any field with your annotation and Easy Properties will automatically use the registered annotation processor to load the value, convert it to the field type and set it to the field value.
