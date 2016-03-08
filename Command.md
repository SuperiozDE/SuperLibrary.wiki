## Creation
Because the bukkit system of creating commands is really clumsy I created a new one (I know bungeecords' isn't). It works simply with annotations. I think an example says more than thousand words. Code:
```Java
@Command(label = "command", // Should be clear
         aliases = {"cmd", "simplycommand"}, // Should be clear
         desc = "Just a command", // Should be clear
         min = 1, // Minimum amount of arguments
         max = 2, // Maximum amount of arguments
         permission = "plugin.command", // Should be clear
         usage = "<just> [arguments]", // Example: /command <just> [arguments]
         commandTarget = AllowedCommandSender.PLAYER, // Should be clear
         flags = {"a", "b", "c"}) // Example: /command -n flagArgument -t flagArgument2
public class TestCommand implements CommandCase { // Here you need to implement CommandCase

  @Override
  public void execute(CommandContext context){
    // Code here
  }

}
``` 
Now the main command is complete, but sometimes you want to add subcommands like `/command subCommand1 subCommand2`. To do this, simply add new methods to your main command class (In our example `TestCommand`) or directly a new class where your subcommand methods stand. A subcommand method looks e.g. like this:
```Java
// You see that the annotation is the same
@Command(label = "subcommand",
	 aliases = {"sc", "subcmd"},
	 desc = "Just a subcommand",
	 min = 1,
	 max = 2,
	 permission = "plugin.command.subcommand",
	 usage = "[just] [arguments]",
	 commandTarget = AllowedCommandSender.PLAYER,
	 flags = {"a", "b", "c"})
public void subCommandMethod(CommandContext context){
	// Code here
}
```
But what if you want to make a command like `/command subCommand subCommand2`? Well, there's a solution: Nested commands. They work similarly to subcommands but you can nest them. Example:
```Java
// This example would create a command like /command subCommand subCommand2 subCommand3 [...]
// The @Command annotation is the same but you need to add the @Command.Nested annotation
// and the commandName of the parent

@Command(label = "subcommand")
public void subCommandMethod(CommandContext context){
  // Code here
}

@Command.Nested(parent = "subcommand")
@Command(label = "subcommand2")
public void subCommandMethod2(CommandContext context){
  // Code here
}

@Command.Nested(parent = "subcommand2")
@Command(label = "subcommand3")
public void subCommandMethod3(CommandContext context){
  // Code here
}
```
***
## Registration and Tabcompleter
Now you have to register the command (and maybe the subcommands). Simply use this in your onEnable method:
```Java
// You need an try-catch block because there could be an error during registration
try{
  BukkitLibrary.registerCommand(mainCommandClass, subCommandClasses);
  // In bungeecord this would look similarly:
  // BungeeLibrary.registerCommand(mainCommandClass, subCommandClasses, consumerForAnError);
}
catch(CommandRegisterException e){
  e.printStackTrace();
}
```
Last thing to say, there's a thing in bukkit called `TabCompleter`, which you can add to your command as well. Just add `tabCompleter = YourTabCompleterClass.class` to your command annotation. The tab completer class is a class which extends `BukkitTabCompleter`. Example:
```Java
public class TestTabCompleter extends BukkitTabCompleter {

  // You don't have to create an instance of this class
  // Just put the class object into the annotation (For this example `TestTabCompleter.class`)
  public TestTabCompleter(CommandWrapper wrapper){
    super(wrapper);
  }

  // This is the method which returns strings to complete the input
  // Example: /command o(ne) tw(o) thr(ee)
  // Where the () thing is the completation of this method
  @Override
  public List<String> onTabComplete(TabCompleterContext context){
    // The string list as mentioned above
    return Arrays.asList("one", "two", "three");
  }

}
```
Now the command is finished. You can handle all registered command with the `CommandHandler` class. If you want to get every command, use `List<CommandWrapper> list = CommandHandler.getCommands();`. This system works for bungeecord as well but the tabcompleter.
