# Command Documentation

Documentation is an annoying thing, but it's necessary. Besides automatically generated help embeds it is also possible to generate command documentation in mardkown format.

Simply create a new [CommandDocumentation](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/documentation/CommandDocumentation.html) and pass in a [CommandList](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/data/CommandList.html) to generate the documentation from, the prefix placeholder used in annotations and a prefix to replace the placeholder with. Once the `generate` method was called you can save the markdown to a file.

```java
CommandDocumentation commandDocumentation = new CommandDocumentation(new CommandList(jdaCommands.getCommands()), "{prefix}", "!");
commandDocumentation.generate();
commandDocumentation.saveToFile(new File("path/to/file/docs.md"));
```
