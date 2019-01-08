Every player has a history, you are also able to create custom entries.

We have only document simple functions. The history object has many other functions, use the javadocs.

### Index
* [Get an activ ban](#Get-an-activ-ban)
* [Get a last kick](#Get-a-last-kick)
* [Get a last warn](#Get-a-last-warn)
* [Get all bans](#Get-all-bans)
* [Query a history](#Query-a-history)
* [Create a custom entry](#Create-a-custom-entry)
***


### Get an activ ban
Get an activ ban from a history.
```
Ban#getBan(BanType.NETWORK);
```

***

### Get a last kick
Get the last kick from a player.
```
Kick#getLastKick();
```

***

### Get a last warn
Get the last warn from a player.
```
Warn#getLastWarn();
```

### Get all bans
Get all bans from a history.
```
List<Ban>#getBan(BanType.NETWORK);
```

***

***

### Query a history
You can query a history for getting specific entries.

Create a new HistoryFilter and use this:
```
List<HistoryEntry>#history.getEntries(MyFilter);

```

***


### Create a custom entry
You are able to create custom entries, for example an own warn.

To create own entries use the [HistoryEntry](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/player/history/entry/HistoryEntry.java) object. 

Add a entry to a player with:

```
Integer#player.addToHistory(YouEntry); //A id will be generated
```


**Example:**
* [Ban](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/player/history/entry/Ban.java)
* [Kick](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/player/history/entry/Kick.java)
* [Warn](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/player/history/entry/Warn.java)