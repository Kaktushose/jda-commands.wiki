# Help Command

Help messages are generated automatically by this framework and will by default listen to the label `help`. There are two types of help messages:

An overview message containing information about all available commands...

![embed default help](https://cdn.discordapp.com/attachments/545967082253189121/934774943261028362/unknown.png)

...or a specific help message containing information about a specific command

![embed specific help](https://cdn.discordapp.com/attachments/545967082253189121/934775332530184283/unknown.png)

As you can see, there is some information about the commands, like category or description, that cannot be generated automatically. This information can be specified via the [`@Command`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Command.html) annotation. The pattern `{prefix}` can be used in every field of the [`@Command`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Command.html) annotation and will be replaced with the actual prefix of the guild where the help command got invoked. The default value for all attributes is `N/A` and the default category is `other`.

```java
@CommandController
public class ReportCommand {

    @Command(value="report", name = "report member", desc = "Reports a member", usage = "!report @Member reason", category = "Moderation")
    public void onCommand(CommandEvent event) {

    }

}
```
