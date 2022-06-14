# Type Adapter System

The default argument parser of this framework supports all primitive data types, the JDA entities `Member`, `User`, `TextChannel` and `Role`. However, you can define additional type adapters:

```java
@Component
public class FooAdapter implements TypeAdapter<Foo> {

    @Override
    public Optional<Foo> parse(@NotNull String raw, @NotNull CommandContext context) {
        return Optional.of(new Foo(raw));
    }
}
```

