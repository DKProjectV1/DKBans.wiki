DKBans has many official extensions that adds many new features to DKBans.

If you have a useful extension, then you can send us the link and sourcecode and we will add the description and sourcecode to GitHub.

### Available extensions
* [Ban broadcast](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#ban-broadcast)
* [Report reward for DKCoins](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#report-reward-for-dkcoins)
* [Report connect](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#report-connect)
* [Console command extension](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#console-command-extension)
* [MotdManager extension](#motdmanager-extension)
* [Maintenance extension](#maintenance-extension)
* [DKPerms connection](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#dkperms-connection)
* [Rest api server](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#rest-api-server)
* [GuiExtension](https://github.com/DevKrieger/DKBans/wiki/Official-extensions#guiextension)

***
### Ban broadcast
The ban broadcast extension sends a broadcast when a player gets banned, muted, kicked, unbanned or warned.

Permission to receive a message: ``dkbans.banbroadcast.receive``

***

### Report reward for DKCoins
The report rewards extensions gives a player for an accepted report coins.

In the config you can set how many coins a player gets.

This extension requires also [DKCoins](https://www.spigotmc.org/resources/dkcoins-coinsystem-mysql-sqlite-mongodb-json-german-english.39159/)

***

### Report connect
As soon a reported player switched a server, the staff which is checking this player will automatically be sent to the new server of this player.

So the staff is always on the same server as the player, which he is checking.

***

### Console command extension
With this extension you can execute advanced ban, kick, unban and warn commands from your console. This is useful for your anticheat or auto banning players over the console.

All commands can only be performed by the console.

#### Commands
* /cban
* /ckick
* /cunban
* /cwarn

More information about this commands in your console.

***

### MotdManager extension
A simple extension for handling your motd. You can set different motds, which will randomly be taken.

Command: /motd | dkbans.motd

***

### Maintenance extension
A simple extension for handling maintenance work on your network. You can set a auto timeout and a reason for your maintenance.

Command: /maintenance | dkbans.maintenance.change

Join permission: dkbans.maintenance.join

***

### DKPerms connection
This extension connects DKBans with DKPerms for synchronising color from the permission groups and checking offline player permissions.

This extension requires also [DKPerms](https://www.spigotmc.org/resources/dkperms-permissionsystem-mysql-yaml-bukkit-bungeecord-german-english-30-new-year-sale.58810/)

***

### Rest api server
This extension is completly rest api of DKBans, you are able to ban, warn or get inforamtion about a player over the web. With this you are able to integrate external system completly to your minecraft server.

* [Rest api documentation](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Rest-Api-(Extension))
* [Create an own rest api handler](https://github.com/DevKrieger/DKBans/wiki/Development-%7C-Create-a-rest-api-handler-(Extension))

***

### GuiExtension
SpigotMc: https://www.spigotmc.org/resources/dkbansguiextension.63875/

This extension brings gui's for the most commands in DKBans. If you use BungeeCord, you have disable every command in the config.yml for the gui's, you want to use. If you use Bukkit, do the same in the config.yml on your bukkit server.

Developer: Fridious (https://github.com/Fridious)