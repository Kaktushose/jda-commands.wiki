# Parameter Options

## Optional Parameters
Sometimes, a parameter doesn't need to present in order to execute the command. Therefore parameters that aren't mandatory for command execution can be annotated with  [`@Optional`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Optional.html). An optional parameter can be followed by another optional parameter, but not by a non-optional parameter.

It is also possible to pass a default value which will be used instead if the argument isn't present. The default value will be handled as a normal input and thus the ArgumentParser will try to parse it. If the parsing fails the command will still be executed but with empty or possible null values.
```java
@CommandController
public class BanCommand {

    @Command("ban")
    public void ban(CommandEvent event, Member member, @Optional("not given") String reason) {
       member.ban(reason).queue();
    }

}
```
## Concatenating Arguments
Some commands may need a parameter that does not consist of a single char or word. Especially parameters that represent a reason can contain several words or sentences. Since the input gets split at every space, the sentence is cut up in single arguments. To concatenate them again, you can annotate the last parameter of a method with [`@Concat`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Concat.html). Parameters annotated with Concat will be assigned with a concatenated String of all remaining arguments. Therefore the parameter must be a String and must also be the last parameter defined. Any other occurrence will result in an error.
```java
@CommandController
public class BanCommand {

    @Command("ban")
    public void ban(CommandEvent event, Member member, @Concat String reason) {
       member.ban(reason).queue();
    }

}
```