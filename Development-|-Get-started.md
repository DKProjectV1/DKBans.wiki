DKBansV2 has a big developer API to customisable the plugin completely. 

If you have questions or problems about the api, use our development channel on our discord for discussing with other developers.

We have described simple examples about the DKBans api, use our javadocs for seeing all possibilities with the api.

### Maven

#### Repository
```
<repositories>
    <repository>
        <id>bansystem-repo</id>
        <url>https://raw.githubusercontent.com/DevKrieger/repository/master/</url>
    </repository>
</repositories>
```

#### Dependency

```
<dependencies>
    <dependency>
        <groupId>ch.dkrieger.bansystem.lib</groupId>
        <artifactId>bansystem-lib</artifactId>
        <version>2.1.2</version>
        <scope>provide</scope>
    </dependency>
    <dependency>
        <groupId>ch.dkrieger.bansystem.bukkit</groupId>
        <artifactId>bansystem-bukkit</artifactId>
        <version>2.1.2</version>
        <scope>provide</scope>
    </dependency>
    <dependency>
        <groupId>ch.dkrieger.bansystem.bungeecord</groupId>
        <artifactId>bansystem-bungeecord</artifactId>
        <version>2.1.2</version>
        <scope>provide</scope>
    </dependency>
</dependencies>
```
### Javadocs
JavaDocs will be created soon.

### Developer Index

* [NetworkPlayer](Development-%7C-NetworkPlayer)
  * [Get a player](Development-%7C-NetworkPlayer#get-a-player)
  * [Get information](Development-%7C-NetworkPlayer#simple-getter)
  * [Properties](Development-%7C-NetworkPlayer#properties)
  * [History](Development-%7C-NetworkPlayer#history)
  * [Ban a player](Development-%7C-NetworkPlayer#ban-a-player)
  * [Kick a player](Development-%7C-NetworkPlayer#kick-a-player)
  * [Warn a player](Development-%7C-NetworkPlayer#warn-a-player)
  * [Report a player](Development-%7C-NetworkPlayer#report-a-player)
* [OnlineNetworkPlayer](7C-OnlineNetworkPlayer)
  * [Get a online player](Developer-%7C-OnlineNetworkPlayer#get-a-online-player)
  * [Send a message](Developer-%7C-OnlineNetworkPlayer#send-a-message)
  * [Connect a player to a server](Developer-%7C-OnlineNetworkPlayer#connect-a-player-to-a-server)
  * [Performe a player to execute a command](Developer-%7C-OnlineNetworkPlayer#performe-a-player-to-execute-a-command)
* [History](Development-%7C-History)
  * [Get an activ ban](Development-%7C-History#Get-an-activ-ban)
  * [Get a last kick](Development-%7C-History#Get-a-last-kick)
  * [Get a last warn](Development-%7C-History#Get-a-last-warn)
  * [Get all bans](Development-%7C-History#Get-all-bans)
  * [Query a history](Development-%7C-History#Query-a-history)
  * [Create a custom entry](Development-%7C-History#Create-a-custom-entry)
* [Filter and Broadcast](Development-%7C-Filter-and-Broadcast)
  * [Get filters](Development-%7C-Filter-and-Broadcast#Get-filters)
  * [Check if a message is blocked](Development-%7C-Filter-and-Broadcast#Check-if-a-message-is-blocked)
  * [Create a filter](Development-%7C-Filter-and-Broadcast#Create-a-filter)
  * [Delete a filter](Development-%7C-Filter-and-Broadcast#Delete-a-filter)
  * [Register a broadcast build adapter](Development-%7C-Filter-and-Broadcast#Register-a-broadcast-build-adapter)
  * [Get all broadcasts](Development-%7C-Filter-and-Broadcast#Get-all-broadcasts)
  * [Get all auto enabled broadcasts](Development-%7C-Filter-and-Broadcast#Get-all-auto-enabled-broadcasts)
  * [Get a broadcast](Development-%7C-Filter-and-Broadcast#Get-a-broadcast)
  * [Create a new broadcast](Development-%7C-Filter-and-Broadcast#Create-a-new-broadcast)
  * [Update a broadcast](Development-%7C-Filter-and-Broadcast#Update-a-broadcast)
  * [Delete a broadcast](Development-%7C-Filter-and-Broadcast#Delete-a-broadcast)
* [Events](Development-%7C-Events)
* [NetworkCommand](Development-%7C-NetworkCommand)
* [Network](Development-%7C-Network)
  * [Get players on a server](Development-%7C-Network#get-players-on-a-server-name)
  * [Broadcast a message ](Development-%7C-Network#Broadcast-a-message)
  * [Send a joinme](Development-%7C-Network#send-a-joinme)
  * [Send a team message](Development-%7C-Network#Send-a-team-message)
  * [Filter and broadcast reload](Development-%7C-Network#Filter-and-broadcast-reload)
  * [Create a custom network](Development-%7C-Network#Create-a-custom-network)
* [Custom storage](Development-%7C-Custom-storage)
* [Platform integration](Developer-%7C-Platform-integration)
* [Rest api (extension)](Development-%7C-Rest-Api-(Extension))