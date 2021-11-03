One of the best features of this simple library is that it comes with its own command help.
The current format can easily be changed by a developer like you. First we need to understand how it works though.

## The SimpleHelpFormatter
Each root command (the one that is at the start `/test`) has it's own SimpleHelpFormatter. This formatter is used by its children too.
This formatted can be changed when creating the class. One can simply change only the plugin name or implement a custom formatter.

### Change only the header
The SimpleHelpFormatter provided allows to change the header name of the command help. You can use the following code to do so:
```java
    public SimpleTestCommand() {
        super("test",  false);

        addCommand(new SubCommandPlayerOnly());
        getHelpFormatter().setPluginName("YOUR NEW NAME HERE");
    }
```

### Change the whole format
In order to change the whole format you need to implement your own instance of the SimpleCommandFormatter
// TODO: write this