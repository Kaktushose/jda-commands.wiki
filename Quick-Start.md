After the [Setup](https://github.com/Kaktushose/jda-commands/wiki/Setup) is done you can now go on and create your first command.

## Starting the Framework

The easiest way to start the framework looks like this: 

```java
JDACommandsBuilder.startDefault(jdaInstance);
```

Of course you can also use your own settings:

```java                                                                                 
JDACommandsBuilder.startDefault(jdaInstance,
                                "!",  // prefix
                                true, // ignore bots
                                true, // ignore label case
                                true);// use bot mention as prefix
```

You can also access all settings after startup:

```java
JDACommands jdaCommands = JDACommandsBuilder.startDefault(jdaInstance, "!");
jdaCommands.getSettings().setPrefix("?");
```

## Making a simple PingPong Command 

This command will simply listen to `!ping` and will response with `Pong!`.

```java
@CommandController
public class PingCommand {

    @Command("ping")
    public void onPing(CommandEvent event) {
        event.reply("Pong!");
    }

}
```

## Making a Greet Command 

This command is a little bit more advanced and will listen to `!greet @Member` whereas the Member is optional. if no member is given, the bot will simply reply with `Hello World`, otherwise with `Hello @Member`.

```java
@CommandController
public class GreetCommand {

    @Command("greet")
    public void onGreet(CommandEvent event, @Optional Member member) {
        event.reply("Hello %s!", member == null ? "World" : member.getAsMention());
    }

}
```
As you can see, no argument validation or parsing is needed. All this happens automatically in the background. This kind of argument parsing supports any primitve data types as well as the JDA entities `Member, User, TextChannel and Role`. The JDA entities can be parsed by a mention, the name or the id of the entity. 

If you don't want to use this feature, simply use a String array after the CommandEvent parameter.   
```java
@Command("label")
public void foo(CommandEvent event, String[] args) {...}
```
