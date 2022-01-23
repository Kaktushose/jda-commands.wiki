# Own Parameter Constraints

You can also create your own parameter constraints. Let's create a constraint that will check if the parameter starts with the specified String. First, create the annotation:

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(String.class) // define the types your constraint can validate
public @interface StartsWith {

    String value();

    String message() default "Parameter doesn't start with required value!";

```

Then, implement the Validator:

```java
public class StartsWithValidator implements Validator {

    @Override
    public boolean validate(@NotNull Object argument, @NotNull Object annotation, @NotNull CommandContext context) {
        StartsWith startsWith = (StartsWith) annotation;
        String string = (String) argument;
        return string.startsWith(startsWith.value());
    }
}
```

Finally, register the Validator:

```java
jdaCommands.getValidatorRegistry().register(StartsWith.class, new StartsWithValidator());
```
