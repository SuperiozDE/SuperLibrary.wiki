Because the bukkit system of creating commands is really clumsy I created a new one. It works simply with annotations. I think an example says more than thousand words. Code:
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
// Not completed yet!
