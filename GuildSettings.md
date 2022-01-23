# GuildSettings

The [DefaultSettingsProvider](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/settings/DefaultSettingsProvider.html) will always return the same settings for all guilds.
To change the settings or to implement guild specific settings, you have to implement your own [SettingsProvider](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/settings/SettingsProvider.html).

```java
@Component
public class CustomSettingsProvider implements SettingsProvider {

    @Override
    public GuildSettings getSettings(@Nullable Guild guild) {
        return new GuildSettings().setPrefix("?");
    }

}
```

The [@Component](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Component.html) annotation tells jda-commands to use this class instead of the [DefaultSettingsProvider](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/settings/DefaultSettingsProvider.html). Alternatively, you can pass an instance of your class to the jda-commands object:

```java
jdaCommands.getImplementationRegistry().setSettingsProvider(new CustomSettingsProvider());
```

Another option is to create a `jdac.properties` file inside the resources folder and define the settings there. jda-commands will load them automatically.

```properties
prefix=?
ignoreCase=false
```

Furthermore, you can store your GuildSettings as json:

```java
GuildSettingsJsonRepository repository = new GuildSettingsJsonRepository("settings.json");
repository.save(1234, new GuildSettings());
GuildSettings settings = repository.findById(1234).orElseThrow();
```
