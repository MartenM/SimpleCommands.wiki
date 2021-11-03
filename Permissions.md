# Permissions
One of the features that makes SimpleCommands is easy to use is the fact that the permission handling is taken care of by the SimpleCommand class.
The only thing you need to do is define them and the library will take control of the rest!

## Root commands
Commands that have sub-commands can specify their own permission node. This node is usually not being tested for. It's present such that sub-commands can stack their own permission on top if they would like to do that. Giving your root command a permission node is highly recommended.

An example root command:
```java
public class DebugCommand extends SimpleCommand {

    public DebugCommand() {
        super("debug", "example.commands.debug", false);

        addCommand(new SimpleKillPlayer());
        addCommand(new SimpleTeleport());
    }
}
```


## Sub commands
After having defined a root command we can attach new SimpleCommands to it as you might have seen it already.
For simplicity we will only show their constructor here:
```java
public SimpleKillPlayer() {
  super("kill", "+kill", false);
}

public SimpleTeleport() {
  super("tp", "a.custom.permission", true);
}
```
The SimpleKillPlayer command has the permission: `+kill`. The `+` operator attaches the permission to that of the parent. The parents' permission, in this case, is: `example.commands.debug`. The final permission for this command will be `example.commands.debug.kill`. Commands can be stacked like this as much as you want.

The SimpleTeleport command shows that we can still define them our self too.

Please note that the original root permission `example.commands.debug` is never tested for!