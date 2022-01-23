# Basic Command Structure

Commands are defined by methods.

These methods must be `public void` and must be annotated with [`@Command`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Command.html). This annotation should be passed a String value, called the command label. This is what the command will later listen to.

Furthermore, the first parameter of the method must be a [`CommandEvent`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandEvent.html). If this parameter is missing, the command will not be registered at start up.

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

# Labels

## Aliases

To use aliases simply pass several values to the [`@Command`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Command.html) annotation.

```java
@Command({"foo", "bar"})
```

## Label Shortening

Label Shortening is a built-in feature of this framework that can be compared to the auto completion feature of CLIs. Essentially it means that the input doesn't need to be equals to the label. Instead it is sufficient if the input starts with the label. For instance if the label is `foo`, then `f`, `fo` and `foo` are all valid inputs. If more than one command matches the shortened label, then no command gets executed. Of course this also works with aliases.

## Levenshtein Distance

The Levenshtein distance between two words is the minimum number of single-character edits (insertions, deletions or substitutions) required to change one word into the other. For instance, the input tpyo will match the command label typo.

## Quote Parsing

Normally arguments are split at every empty space. This makes it impossible to pass one argument that contains several words. In order to fix this issue, the default event parser can parse quotes. In other words: The input `label "arg0 arg1" arg2` will be parsed to `[label, arg0 arg1, arg2]` instead of `[label, "arg0, arg1", arg2]`.

## Valid Labels

In terms of label validation there are no limitations. Except for `null` everything is allowed. An empty String, a single Char, several Strings separated by spaces, etc, etc. Of course some labels might cause unintended and uncontrollable behavior, e.g. only using empty Strings as labels.
