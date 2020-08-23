# Overview

* [Command Structure](https://github.com/Kaktushose/jda-commands/wiki/Overview#Command-Structure)
* [Labels](https://github.com/Kaktushose/jda-commands/wiki/Overview#Labels)
* [Sub Commands](https://github.com/Kaktushose/jda-commands/wiki/Overview#Sub-Commands)

## Command Structure

Commands are defined by methods. 

These methods must be `public void` and must be annotated with [`@Command`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Command.html). This annotation should be passed a String value, called the command label. This is what the command will later listen to.  

Furthermore, the first parameter of the method must be a [`CommandEvent`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandEvent.html). If this parameter is missing, the command will not be regsitered at start up.

In order for the framework to find the commands or respectively the methods, the class in which the methods are defined must be annotated with [`@CommandController`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/CommandController.html).

Putting it all together, something similar to this comes up:

```java
@CommandController
public class Foo {

    @Command("label")
    public void bar(CommandEvent event) {
       
    }

}
```

## Labels 

### Aliases

To use aliases simply pass several values to the [`@Command`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Command.html) annotation.

```java
@Command({"foo", "bar"})
```

### Label Shortening

Label Shortening is a built-in feature of this framework that can be compared to the auto completion feature of CLIs. Essentially it means that the input doesn't need to be equals to the label. Instead it is sufficient if the input starts with the label. For instance if the label is `foo`, then `f`, `fo` and `foo` are all valid inputs. If more than one command matches the shortened label, then no command gets executed. Of course this also works with aliases. 


### Valid Labels

In terms of label validation there are no limitations. Except for `null` everything is allowed. An emtpy String, a single Char, several Strings separated by spaces, etc, etc. Of course some labels might cause unintented and uncontrollable behaviour, e.g. only using empty Strings as labels. 


## Sub Commands 
Sub comamnds are especially needed for moderation bots because one command, e.g. reporting a user, will have many sub commands for viewing, editing or deleting reports.

In this framework, sub commands are technically no different from normal "stand alone" commands. The only difference is that they all start with the same label.

Instead of doing something like this and defining the "top level" label at every method...

```java
@CommandController
public class SubCommands {

    @Command("label anotherLabel")
    public void foo(CommandEvent event) {
       
    }

    @Command("label yetAnotherLabel")
    public void bar(CommandEvent event) {
       
    }

}
```

...you can also define it once at the [`@CommandController`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/CommandController.html). All command labels defined within this class will now start with the label (and aliases) defined at the [`@CommandController`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/CommandController.html).   

```java
@CommandController("label")
public class SubCommands {

    @Command("anotherLabel")
    public void foo(CommandEvent event) {
       
    }

    @Command("yetAnotherLabel")
    public void bar(CommandEvent event) {
       
    }

}
```

