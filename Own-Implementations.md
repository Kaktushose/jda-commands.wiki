# Advanced Configuration

It's a long way from receiving a message to actually executing a command. Instead of packing all functionality into a mysterious `CommandHandler` class, this framework distributes the tasks to a bunch of classes, which are all located in the [api package](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/package-frame.html).

## Event Processing

When a `GuildMessageReceivedEvent` gets triggered, the [`EventParser`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html) will first [validate](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html#validateEvent-net.dv8tion.jda.api.events.message.guild.GuildMessageReceivedEvent-com.github.kaktushose.jda.commands.entities.CommandSettings-) and then [parse](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html#parseEvent-net.dv8tion.jda.api.events.message.guild.GuildMessageReceivedEvent-com.github.kaktushose.jda.commands.entities.CommandSettings-) the event. 

If the event is valid the next step is to check if it's a help command. If this is the case, the event is passed to the [`HelpMessageSender`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/HelpMessageSender.html). A message is a help command if the first label is one of the help labels defined by the [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html). 

If it's not a help command the [`EventParser`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html) will then [check](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html#hasPermission-com.github.kaktushose.jda.commands.entities.CommandCallable-net.dv8tion.jda.api.events.message.guild.GuildMessageReceivedEvent-com.github.kaktushose.jda.commands.entities.CommandSettings-) if the executor has the required permissions. 

After that the [`CommandMapper`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/CommandMapper.html) will try to find a matching command. 

If a matching command was found, the [`ArgumentParser`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/ArgumentParser.html) will then attempt to parse the input to the parameter types required for the command.

If and only if all these steps were successful, a command gets executed.

The [`EmbedFactory`]() provides any embeds that may be needed during the event processing and thus may be called at any time during this process.  

## Creating Own Implementations

All classes inside the [api package](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/package-frame.html) can easily be modified, changed or even reimplemented and the follwing example applies to all api classes. 

To keep it simple, let's just say the input should always be changed to upper case letters. Therefore you need to modify the [`EventParser`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html). 

Create a class that extends the [`EventParser`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html) and override the method(s) you want to change.

```java
public class CustomEventParser extends EventParser {

    @Override
    public String[] parseEvent(GuildMessageReceivedEvent event, CommandSettings settings) {
        // get result from default event parser or implement your own parsing if you want to
        String[] args = super.parseEvent(event, settings);

        // make everything upper case
        for (int i = 0; i < args.length; i++) {
            args[i] = args[i].toUpperCase();
        }

        return args;
    }

}
```

Finally you will need to pass an instance of your own [`EventParser`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/api/EventParser.html) to the [`JDACommandsBuilder`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html).

```java
jdaCommandsBuilder.setEventParser(new CustomEventParser());
```

If you want to dig even deeper and make changes to the internal classes, you should either write your own framework or start contributing to this project.  
