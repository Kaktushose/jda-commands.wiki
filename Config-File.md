# Config File

All settings applied via the [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) can also be declared inside a `yaml` file. To be loaded automatically, the file must be located in the `resources` folder and must be named  `settings.yaml`. 

The framework will only look for a config file, if you are using the [`JDACommandsBuilder`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommandsBuilder.html). 

Also please note that loading a config file will override all values that were applied beforehand. So if you use a config file but also want to apply settings at runtime, make sure that you apply them only after the [`JDACommands`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/JDACommands.html) object was builded. 

Any changes made at runtime, will **not** be stored inside the config file. The config file is supposed to be a static read-only file. 

## Format

A complete [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html) object would look like this: 

```yaml
prefix: "!"
ignoreBots: true
ignoreLabelCase: true
botMentionPrefix: true
mutedUsers:
    - 1234567890
mutedChannels: 
    - 0987654321
helpLabels:
    - "help"
guildPrefixes:
    - 1234567890: "!"
```
Of course you don't have to define all values. If a value isn't present in the config file, the default value will be used instead. 

## Loading a File Manually 

You can also load a yaml file manually by using the [`YamlLoader`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/internal/YamlLoader.html). This might be useful if your config file isn't located in the resources folder or has a different name.

```java
CommandSettings commandSettings = YamlLoader.load("path/to/file");