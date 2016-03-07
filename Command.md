Because the bukkit system of creating commands is really clumsy I created a new one. It works simply with annotations. I think an example says more than thousand words. Code:
```
@Command(label = "command",
         aliases = {"cmd", "simplycommand"},
         desc = "Just a command",
         min = 1,
         max = 2,
         permission = "plugin.command",
         usage = "<just> [arguments]",
         commandTarget = AllowedCommandSender.PLAYER,
         flags = {"a", "b", "c"})
public class TestCommand implements CommandCase {

  @Override
  public void execute(CommandContext context){
    // Code here
  }

}
``` 
// Not completed yet!
