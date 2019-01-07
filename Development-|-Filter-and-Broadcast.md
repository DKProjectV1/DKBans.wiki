Manage filters and broadcasts.

### Index
* [Get filters](#Get-filters)
* [Check if a message is blocked](#Check-if-a-message-is-blocked)
* [Create a filter](#Create-a-filter)
* [Delete a filter](#Delete-a-filter)
* [Register a broadcast build adapter](#Register-a-broadcast-build-adapter)
* [Get all broadcasts](#Get-all-broadcasts)
* [Get all auto enabled broadcasts](#Get-all-auto-enabled-broadcasts)
* [Get a broadcast](#Get-a-broadcast)
* [Create a new broadcast](#Create-a-new-broadcast)
* [Update a broadcast](#Update-a-broadcast)
* [Delete a broadcast](#Delete-a-broadcast)

***


### Get filters
Get all registered filters from the network.
```
List<Filter>#BanSystem().getInstance().getFilterManager().getFilters(); //Get all filters

List<Filter>#BanSystem().getInstance().getFilterManager().getFilters(FilterType.MESSAGE); //get all filters from a type
```


***

### Check if a message is blocked
Check if a message is blocked by a filter type.
```
Boolean#BanSystem().getInstance().getFilterManager().isBlocked(FilterType.MESSAGE,"check this");
```

***

### Create a filter
Create custom filters for your network.
```
Filter#BanSystem().getInstance().getFilterManager().createFilter(FilterType.MESSAGE,FilterOperation.CONTAINS,"test");
```

***

### Delete a filter
Delete a filter by the filter id.
```
BanSystem().getInstance().getFilterManager().deleteFilter(2);
```


***

### Register a broadcast build adapter
You can register custom build adapters for building a broadcast, a build adapter will be replace through your text.

Example: ``[player] -> Dkrieger``
```
BanSystem().getInstance().getBroadcastManager().registerBuildAdapter("player",new BuildAdapter ...);
```


***

### Get all broadcasts
Get all broadcast from the network.
```
List<Broadcast>#BanSystem().getInstance().getBroadcastManager().getBroadcasts();
```

***

### Get all auto enabled broadcasts
Get all broadcast which have auto sending enabled.
```
List<Broadcast>#BanSystem().getInstance().getBroadcastManager().getAutoBroadcasts();
```


***

### Get a broadcast
Get a broadcast by his id.
```
Broadcast#BanSystem().getInstance().getBroadcastManager().getBroadcast(39);
```


***

### Create a new broadcast
Create a new broadcast message, you can also use the broadcast object.
```
Broadcast#BanSystem().getInstance().getBroadcastManager().createBroadcast("My message");
```


***

### Update a broadcast
Update a existing broadcast, use the broadcast object.
```
BanSystem().getInstance().getBroadcastManager().updateBroadcast(myBroadcast);
```

***

### Delete a broadcast
Delete a broadcast by his id.
```
BanSystem().getInstance().getBroadcastManager().deleteBroadcast(30);
```
