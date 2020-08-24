# Dependency Injection

Normally, it's very easy to inject dependencies into a class. Just pass in everything you need as  constructor parameters. But since this framework takes care off all command classes and their instances, using the constructor isn't possible anymore. Therefore this framework provides an basic implementation of annotation driven dependency injection. For more complex use cases I recommend using [Guice](https://github.com/google/guice), but for the majority of cases the framework implementation should be sufficient.

## Add Dependencies to Command Classes

To add a dependency to a class just annotate a field with [`@Inject`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Inject.html). The access modifier of the field must be `public` and of course the field must be defined inside a class annotated with [`@CommandController`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/CommandController.html).

```java
@CommandController
public class Foo {

    @Inject
    public Bar barDependency;

}
```

## Provide Dependencies

Now you have to make the dependencies available for the framework in order to make them injectable. Therefore you will need a class that implements the [`Provider`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/Provider.html) Interface. Inside that class you can then define getter methods which must also be annotated with [`@Produces`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Produces.html).

```java
public class BarProvider implements Provider {

    @Produces
    public Bar getBarDependency() {
        return new Bar();
    }

}
```

Finally you will need to pass an instance of this class to the [`JDACommandsBuilder`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html).

```java
jdaCommandsBuilder.addProvider(new BarProvider());
```