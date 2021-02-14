# Using Arguments

At the moment, commands look like this:
```java
@CommandController
public class Foo {

    @Command("label")
    public void bar(CommandEvent event) {
       
    }

}
```
However, commands also need arguments. There are two ways of accessing arguments:

## Using the Argument Parser

This framework supports argument parsing based on the method signature. If your command needs an Integer, simply add it as a parameter. The framework will take care of the input validating and argument parsing. If the input provided by the user can't be casted into an Integer, the command execution will fail and the framework will automatically send a help message describing the syntax error. The default argument parser of this framework supports all primitive data types, the JDA entities `Member`, `User`, `TextChannel` and `Role` as well as any class having a constructor that consumes only a String. 

For example, let's say you are writing a ban command with the following syntax: `!ban @Member delDays reason`. Then you can simply add all parameters needed to the method signature and start writing the command:
```java
@CommandController
public class BanCommand {

    @Command("ban")
    public void ban(CommandEvent event, Member member, Integer delDays, String reason) {
       member.ban(delDays, reason).queue();
    }

}
```
_Referring to the [JDA Docs](https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/entities/Member.html#ban(int,java.lang.String)) `delDays` means the history of messages, in days, that will be deleted._

## No Argument Parsing

If you don't want to use this feature, you can still access the provided arguments. Just add a String array as a parameter. This array will contain all arguments provided by the user. Please note that a command can only use one of the two methods, it's not possible to mix them up. 

```java
@CommandController
public class Foo {

    @Command("label")
    public void bar(CommandEvent event, String[] args) {
       
    }

}
```

