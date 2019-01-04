The onlineNetworkPlayer is a player which is online on your network. You can get a player on your spigot or BungeeCord server, the player will be synchronized on your network.

### Index
* [Get a online player](https://github.com/DevKrieger/DKBans/wiki/Developer-%7C-OnlineNetworkPlayer#Get-a-online-player)
* [Simple getter](https://github.com/DevKrieger/DKBans/wiki/Developer-%7C-OnlineNetworkPlayer#Simple-getter)
* [Send a message](https://github.com/DevKrieger/DKBans/wiki/Developer-%7C-OnlineNetworkPlayer#Send-a-message)
* [Connect a player to a server](https://github.com/DevKrieger/DKBans/wiki/Developer-%7C-OnlineNetworkPlayer#Connect-a-player-to-a-server)
* [Performe-a-player-to-execute-a-command](https://github.com/DevKrieger/DKBans/wiki/Developer-%7C-OnlineNetworkPlayer#Performe-a-player-to-execute-a-command)

***

### Get a online player

```
// Get a player by his name
OnlineNetworkPlayer player = BanSystem.getInstance().getPlayerManager().getOnlinePlayer("Dkrieger");

//Get a player by his uuid
OnlineNetworkPlayer player = BanSystem.getInstance().getPlayerManager().getOnlinePlayer(uuid);

// Get a player by his id
OnlineNetworkPlayer player = BanSystem.getInstance().getPlayerManager().getOnlinePlayer(1);

// Search a player by a name, uuid or id
OnlineNetworkPlayer player = BanSystem.getInstance().getPlayerManager().searchOnlinePlayer("Dkrieger");
```

***

### Simple getter
```
String#getName(); //Get the name of the player.

UUID#getUUID(); //Get the minecraft uuid of the player.

String#getServer(); //Get the server on which the player is.

String#getProxy(); //Get the proxy server on which the player is (This makes only on a cloud sense).

int#getPing(); //Get the ping of the player.

NetworkPlayer@getPlayer() //Get the network player from this online player.
```

***

###  Send a message
Send a message to a player which is online on your network, you can use a normal message or a BungeeCord textComponent. 

```
player.sendMessage("Hey "+player.getName()); //Send a string message

player.sendMessage(new TextComponent("Hey"));//Send a text component message
```

***

### Connect a player to a server
You can connect a player toantoher server (You can also use this on your spigot server).

```
player.connect("Lobby-1"); //Connect a player to a server (String).
```
***
### Performe a player to execute a command.
The player will execute this command on the proxy.


```
player.executeCommand("/help"); //Performe to execute a command (String).
```
