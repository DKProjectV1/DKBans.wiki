The NetworkPlayer is the main object in DKBans, you can get information from this player or interact with him.

### Get a player

```
// Get a player by his name
NetworkPlayer player = BanSystem.getInstance().getPlayerManager().getPlayer("Dkrieger");

//Get a player by his uuid
NetworkPlayer player = BanSystem.getInstance().getPlayerManager().getPlayer(uuid);

// Get a player by his id
NetworkPlayer player = BanSystem.getInstance().getPlayerManager().getPlayer(1);

// Search a player by a name, uuid or id
NetworkPlayer player = BanSystem.getInstance().getPlayerManager().searchPlayer(1);
```

***

### Simple getter

```
String#player.getName(); // Retruns the players name

String#player.getColoredName(); //Returns the name with the color before

UUID#player.getUUID(); // Retruns the players uuid

Integer#player.getID(); // Retruns the players id

String#player.getCountry(); // Retruns the players country

Long#player.getLastLogin(); // Retruns the last login timestamp

Long#player.getFirstLogin(); // Retruns the first login timestamp

Long#player.getOnlineTime(); // Retruns the online time

List<OnlineSessions>player.getOnlineSessions(); // Retruns the saved online sessions from a player

History#player.getHistory(); // Retruns the history from a player

Boolean#player.isTeamChatLoggedIn(); // Retruns if the player is logged in to team messages

Boolean#player.isReportLoggedIn(); // Retruns if the player receives reports
```
***
### Simple setter
```
player.setTeamChatLogin(boolean login) // Set if the player reveices team messages

player.setLogin(boolean login) //Set


```
***
### Properties
You can add custome data to a player.

```
//Add and save a custom property
player.getProperties().append("MyCustomProperty","Hey");
player.saveProperties();

//Get a a custom property
String#player.getProperties().getString("MyCustomProperty");
```
***

### History
Each player has a history wich contains information about bans, unbans or kicks. The history calculates always if the player is banned or not.

You are also able to create custom history entries, more information about history entries here. //Note link
```
//Get the history from a player
History history = player.getHistory();

List<HistoryEntry>#history.getEntries(); //Get all entries from a history (Bans, Kicks usw.)

List<HistoryEntry>#history.getEntriesSorted(); //Get all entries sorted by the timestamp

List<Bans>#history.getBans(BanType type); //Get all active bans

Ban#historygetBan(BanType type); //Get an active ban

Kick#historygetLastKick(); // Get the last kick

Unban#historygetLastUnban(); //Get the last unban

Boolean#history.isBanned(); //If the player is banned (Chat or Network)

Boolean#history.isBanned(BanType type); //If the player is banned fo a specified type (Chat or Network)

```

***

### Ban a player

***

### Kick a player

***

### Warn a player

***

### Unban a player

***

### report a player