# CommandSettings

The [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) class provides a basic level of configuration. All the settings can be changed at runtime. 

You can either pass an instance of [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) to the [`JDACommandsBuilder`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html)... 

```java
commandSettings.setPrefix("!")
        .setIgnoreBots(true)
        .setIgnoreLabelCase(true)
        .setBotMentionPrefix(true);
       

jdaCommands = jdaCommandsBuilder.setDefaultSettings(commandSettings).build();
```

...or you can just pass the most basic settings to the static bootstrap method [`JDACommandsBuilder#start`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html#start-net.dv8tion.jda.api.JDA-java.lang.String-boolean-boolean-boolean-).

```java                                                                                 
jdaCommands = jdaJDACommandsBuilder.start(jdaInstance,
        "!",  // prefix
        true, // ignore bots
        true, // ignore label case
        true);// use bot mention as prefix
```

Each guild can have its own [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) object. You can pass a Map to the the [`JDACommandsBuilder`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html) containing key value pairs with the guild id as key and a [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) object as value. *See the [JavaDocs](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html#setGuildCommandSettings-java.util.Map-) for details.*

The default [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) instance can be accessed later on by calling 

```java
jdaCommands.getDefaultSettings();
```

Guild specific [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) instances can be accessed later on by calling 

```java
jdaCommands.getGuildSettings().get(guildId);
```

The returned Map is mutable and any changes will be applied respectively. 

# Overview

## Prefix

The prefix is what the bot will listen to. Except for `null` any values are allowed.

## Prefix Aliases

You can also define a set of alternative prefixes that the bot will listen to as well. Via the [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) you only access a mutable Set that can then be modified to add or remove prefix aliases.   

```java
commandSettings.getPrefixAliases().add("AVeryFancyPrefix");
```

Please note that only the default prefix will be used for any help message generation.

## Ignore Bots

This indicates whether bot accounts should be able to invoke commands or not. This should always be true in order to prevent deadlocks and thus this is active by default.

## Label Ignore Case

This indicates whether the case of a label should be ignored or not. For instance, if this is active, inputs `FOO`, `fOO`, `FoO` and so on will all match the label `foo`. This is active by default. 

## Bot Mention Prefix

This indicates whether a bot mention should be a valid prefix or not. For instance, if this is active, `@BotMention foo` will work as well as `!foo`. This is active by default. 

## User & Member Blocklist

This should be self explaining. Muted users cannot execute any commands and inside a muted channel no commands can be executed at all. However, these settings work a bit differently then the other settings. Via the [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) you only access a mutable Set that can then be modified to mute or unmute users or channels. For example to unmute all users you just clear the Set.

```java
commandSettings.getMutedUsers().clear();
```

 **If you want to mute a user on a global level you have to add them to the default CommandSettings as well as to each guild specific CommandSettings object.**

## Help Labels

The default help label is `help`. Similiar to the blacklists, the help label can only be changed by modifying the Set directly. For example, to replace the default help label with your own help label, you would need to do this:

```java
commandSettings.getHelpLabels().clear();

commandSettings.getHelpLabels().add("myOwnHelpLabel");
```

## Permissions

The CommandSettings are also used to manage permissions. See the [Permissions Wiki Page](https://github.com/Kaktushose/jda-commands/wiki/Permissions) for more information about it. 