You can create platform independent commands with using the DKBans NetworkCommand, [See here](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/command/defaults/PingCommand.java) an example command.

The NetworkCommand works like a normal bukkit or BungeeCord command.

### Create a command
```
public class MyCommand extends NetworkCommand {

    public MyCommand() {
        super("mycoolcommand","My Cool command","mycommand.permission","Use /myCoolCommand","mcc");
        setPrefix("&8[&cmyCommand&8] ");//Set a prefix
    }
    @Override
    public void onExecute(NetworkCommandSender sender, String[] args) {
        sender.sendMessage(getPrefix()+"Hey"); //Make some stuff.
    }
    @Override
    public List<String> onTabComplete(NetworkCommandSender sender, String[] args) {
        return new ArryList<>(); //Return a lsit with your tab options.
    } 
}
```

### Register a command
```
BanSystem.getInstance().getCommandManager().registerCommand(Your command);
```