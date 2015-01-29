With Projector, you can write your own annotations to load configuration properties from a custom location. The following steps describe how to create your own annotation and how to use it with Projector.

### Create custom annotation

First, you need to create your annotation with all the necessary information about where to load properties, which property to load, etc. You can specify these parameters using public methods in your annotation interface. You can see how the built-in annotations are defined in the `io.github.benas.projector.annotations` package.

### Implement the AnnotationProcessor interface

The `AnnotationProcessor` interface allows you to specify how to process your annotation to load all the necessary parameters specified by the user.

The following is the definition of this interface:

```java
public interface AnnotationProcessor<T extends Annotation> {

    /**
    * Process an annotation of type T to be introspected by Projector.
    *
    * @param annotation the annotation to process.
    * @param field the field annotated with the annotation.
    * @param object the object being configured.
    * @throws Exception thrown if an exception occurs during annotation processing
    */
    void processAnnotation(T annotation, Field field, Object object) throws Exception;

}
```

You can see some examples of how the built-in annotations are processed in the `io.github.benas.projector.processors` package.

### Register the annotation processor within Projector

To register your custom annotation processor within Projector, you can use the `PropertiesInjectorBuilder` API as follows:

```java
//Instantiate Projector properties injector and register custom annotation processor
    PropertiesInjector propertiesInjector = new PropertiesInjectorBuilder()
    .registerAnnotationProcessor(MyAnnotation.class, new myAnnotationProcessor())
    .build();
```

Now you can annotate any field with your annotation and Projector will automatically use the registered annotation processor to load the value, convert it to the field type and set it to the field value.
