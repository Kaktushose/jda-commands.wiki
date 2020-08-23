# Permissions

The permissions system is kept quite simple. A certain permission level is described by a String. This can be whatever you want., e.g. a number, a simple name like `admin` or a domain based system like `user.ban`. To add a permission level to the framework, you don't have to define it explicitly. Just start to use it when writing commands and the framework will add it automatically. 

## Add Permissions to a Command

The [`@Permission`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Permission.html) annotation is used to define what permissions a command requires in order to be executed. You can either annotate an entire class or just one method. If a class is annotated, then all commands inside this class will require this permission. You can also pass an array to add several permissions.

```java
@Permission("some permission")
@CommandController
public class Foo {

    @Permission("another permission")
    @Command("label")
    public void bar(CommandEvent event) {
       
    }

}
```

## Grant Permissions to Users

To add permissions to a user you have to use the [`CommandSettings`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/entities/CommandSettings.html). You can either modify the Set of a certain permission or you can modify the entire Map directly.

`CommandSettings#getPermissionHolders("some permission")` will give you a Set of the ids of all users with the given permission, in this case `some permission`. This Set is mutable and thus can be modified in order to add or remove users from the given permission level. If no users have the given permission level, it will give you an empty set. Also this method is `null` safe. No matter what String you pass, this will always return a Set. 

`CommandSettings#getAllPermissionHolders` will give you instead a Map where the key is the String representing a permission and the value is a Set of the ids of all users with the permission. This Map will be empty at the very beginning, because the framework doesn't add the permissions used in the [`@Permission`](https://kaktushose.github.io/jda-commands/com/github/kaktushose/jda/commands/annotations/Permission.html) annotation automatically. Instead you have to put them into the Map manually, whereas `CommandSettings#getPermissionHolders` will do this automatically. 

```java
// You can either do this
commandSettings.getPermissionHolders("some permissions").addAll(userSet);
// or this to add permissions to users
commandSettings.getAllPermissionHolders().put("some permissions", userSet);

// this will return null since "antoher permission" was never added to the Map
commandSettings.getAllPermissionHolders().get("another permission");
// on the contrary this will return an empty Set
commandSettings.getPermissionHolders("some permissions");
```