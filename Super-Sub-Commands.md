# Super and Sub Commands

So far, all the command controllers always only had one command. However, this isn't often sufficient. Sub commands are especially needed for moderation
bots because one command, e.g. reporting a user, will have many sub commands for viewing, editing or deleting reports.

Super commands are technically no different than sub commands. The only difference is, that a super command will be listed separately in the default help embed and will
have all non-super commands inside the same controller as a sub command.

When a controller has only one command, this command will be implicitly made a super command. For controllers with more than one command you have to explicitly define the super command(s)

In the following example, `report` is a super command and thus will be listed in the default help embed. `report list` is a sub command of `report` and will only be shown inside the specific help embed of `report`.

```java
@CommandController
public class ReportCommand {

    @Command(value="report", isSuper=true)
    public void foo(CommandEvent event) {

    }

    @Command(value="report list")
    public void bar(CommandEvent event) {

    }

}
```

You can also define it once at the [`@CommandController`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/CommandController.html). All command labels defined within this class will now start with the label (and aliases) defined at the [`@CommandController`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/CommandController.html).

```java
@CommandController("report")
public class ReportCommand {

    @Command(isSuper=true)
    public void foo(CommandEvent event) {

    }

    @Command(value="list")
    public void bar(CommandEvent event) {

    }

}
```
