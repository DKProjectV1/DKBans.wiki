You can communicate from any server to your network.

### Index

* [Get players on a server](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Network#Get-players-on-a-server-(name))
* [Broadcast a message ](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Network#Broadcast-a-message)
* [Send a joinme](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Network#send-a-joinme)
* [Send a team message](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Network#Send-a-team-message)
* [Filter and broadcast reload](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Network#Filter-and-broadcast-reload)
* [Create a custom network](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Network#Create-a-custom-network)

***

### Get players on a server (name)
Returns all players on a server.
```
List<String>#BanSystem.getInstance().getNetwork().getPlayersOnServer("Server-1")
```

***


### Broadcast a message 
Broadcast a message to all online players.
```
BanSystem.getInstance().getNetwork().broadcast("My message") //Send a simple text message

BanSystem.getInstance().getNetwork().broadcast(new TextComponent("My message")) //Send a text component

BanSystem.getInstance().getNetwork().broadcast(broadcast) //Send a finished Broadcast
```

***

### Send a joinme
Send a joinme to all online players.
```
BanSystem.getInstance().getNetwork().sendJoinMe(Joinme joinme)
```

***

### Send a team message
Send a message to all online team members.
```
BanSystem.getInstance().getNetwork().sendTeamMessage("My message"); //Send a simple text message

BanSystem.getInstance().getNetwork().sendTeamMessage(new TextComponent("My message"));//Send a text component message
```

***

### Filter and broadcast reload
Reload fitlers and broadcasts on your network.
```
BanSystem.getInstance().getNetwork().reloadFilters(); //Reload all filters

BanSystem.getInstance().getNetwork().reloadBroadcasts(); //Reload all broadcasts
```
***

### Create a custom network

If you want implement a network to for your cloud or platform use the [DKNetwork](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/DKNetwork.java) interface.

#### Examples:
* [CloudNetV2Network](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/cloudnet/v2/CloudNetV2Network.java)
* [BukkitBungeeCordNetwork](https://github.com/DevKrieger/DKBans/blob/master/bansystem-bukkit/src/main/java/ch/dkrieger/bansystem/bukkit/network/BukkitBungeeCordNetwork.java)