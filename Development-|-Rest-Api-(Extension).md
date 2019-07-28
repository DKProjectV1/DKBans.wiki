The json rest api extension is an api which allows you to integrate external systems (Not on your Minecraft server) to DKBans.

Example: https://gist.github.com/DevKrieger/48fee826fa3ae624cc6cc7e4e9957e98

## Index
* [Authentication](#Authentication)
* [Network](#Network)
* [Chatlogs](#Chatlogs)
* [Filter](#Filter)
* [Broadcast](#Broadcast)
* [Player](#Player)

***

## Authentication
To authenticate on a rest api server, it requires an access token. Access tokens can be set in the DKBans config.
The ip must also be whitelisted in the config.

The authentication goes over http headers, use as key "access-token" and as value your custom token (Set in the config).

***

## Network
Get information about you network, network statistics and the online count.

### Available actions (?action=)
| Action |  Description
| --- | --- | 
|info|Network information and statistics.
|sendTeamMessage|Send a message to all online team members.
|reasons|Get all reasons.

### Request
Destionation: https://domain.com/network/

#### Network information
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

#### Team message
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|message|String|true|The message which should be sent to the team.
|onlyLogin|Boolean|false|Send the message only to logged in player in the team chat.

#### Reasons
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

***

## Chatlogs
Get chatlogs from your network.

### Request
Destionation: https://domain.com/chatlog/

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|server|String|false | The name of this server.
|player|String/UUID/iÎnteger|false | The name, uuid or id of a player.
|filter|FilterType(String) |false | Only message which are blocked by this filter type.
|from|Long/Big integer |false | Only messages which are newer than this time.
|to|Long/Big integer |false | Only messages which are older than this time.

***

## Filter
Get, create or delete fitlers.

### Available actions (?action=)
| Action |  Description
| --- | --- | 
|list|List all filters
|create|Create a new chat filter
|delete|Delete a chat filter

### Request
Destionation: https://domain.com/filter/

#### List all filters
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|type|FilterType|false|Only filters with this type.

#### Cerate a Filter
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|type |FilterType |true |The type of the filter (Message/Command etc.).
|message |String |true |The word which should blocked.
|operation |FilterOperation |false |The message check operation (Contains, equals etc.).

#### Delete a Filter
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|id |Integer |true |The id of the filter

***

## Broadcast
Get, create, delete or send broadcasts. 

### Available actions (?action=)
| Action |  Description
| --- | --- | 
|list|List all broadcasts
|create|Create a broadcast
|update|Update a broadcast
|send|Send a available broadcast
|delete|Delete a broadcast
|direct|Broadcast a message on the network

### Request
Destionation: https://domain.com/broadcast/

#### List all broadcasts
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

#### Cerate a Broadcast
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|message |String|true |The broadcast message
|hover|String |false |Broadcast Hover message
|permission|String |false |Permission to see this broadcast
|auto|Boolean |false |Enabled or disable auto sending
|clickType|ClickType |false |The click action
|clickMessage|String |false |The click message (url/command etc.)

#### Update a broadcast
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|id |Integer|true |The broadcast id
|message |String|false |The broadcast message
|hover|String |false |Broadcast Hover message
|permission|String |false |Permission to see this broadcast
|auto|Boolean |false |Enabled or disable auto sending
|clickType|ClickType |false |The click action
|clickMessage|String |false |The click message (url/command etc.)

#### Delete a broadcast
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|id |Integer|true |The broadcast id

#### Send a broadcast
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|id |Integer|true |The broadcast id

#### Send a direct broadcast
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|message|String|true |The display message

***

## Player
Inegrate with player, get infroamtions or ban players. 

### Available actions (?action=)
| Action |  Description
| --- | --- | 
|onlineList|List all online players.
|onlineCount|Get the network online count.
|registeredCount|Get number of registered players.
|info|Get all player information (online time, last login etc.).
|onlineInfo|Get information from a online player (server etc.).
|history|Get the history from a player.
|update|Update information from a player.
|isOnline|Check if the player is online.
|isBanned|Check if the player is banned.
|ban|Ban a player.
|kick|Kick a online player.
|unban|Unban a player.
|warn|Warn a player.
|denyReports|Reject all reports about this player.
|processOpenReports|Set all open reports to processing state.
|sendMessage|Send a message to an online player
|connect|Connect a online player to another server (Single spigot world).
|executeCommand|Force a player to execute a command.
|hasPermission|Check if a player has a permission.

### Request
Destionation: https://domain.com/player/

#### onlineList
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

#### onlineCount
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

#### registeredCount
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

#### info
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.

#### onlineInfo
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.

#### history
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|sorted|Boolean|false|Should the history be returned sorted by the timestamp.

#### update
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reportLogin|Boolean|false|Should the player receive reports (only staff).
|teamChatLogin|Boolean|false|Should the player receive team chat messages (only staff).
|color|String|false|Change the player color.
|appendProperties-key|String|false|Append something to the properties (required a value).
|appendProperties-value|Object|false|Append something to the properties (required a key).
|removeProperties|Object|false|Remove something from the properties by his key.

#### isOnline
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.

#### isBanned
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|type|BanType|false|Check if the player is banned for a specified ban type.

#### Ban

##### Ban with a template
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reasonid|Integer/String|true| The id of the template.
|message|String| false |An extra message for this ban.
|staff|String| true |From who the player is banned (Use a uuid for a ban by a player).

##### Ban with a custom reason
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reason|String|true| Why the player wille be banned.
|duration|Long|true| How log the player should be banned.
|unit|TimeUnit|true| In which unit the duration is (default Days).
|message|String| false |An extra message for this ban.
|staff|String| true |From who the player is banned (Use a uuid for a ban by a player).
|points|Integer| false |How many points should be added to the history.

#### Kick

##### Kick with a template
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reasonid|Integer/String|true| The id of the template.
|message|String| false |An extra message for this ban.
|staff|String| true |From who the player is banned (Use a uuid for a kick by a player).

##### Kick with a custom reason
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reason|String|true| Why the player wille be banned.
|message|String| false |An extra message for this kick.
|staff|String| true |From who the player is kicked (Use a uuid for a kick by a player).
|points|Integer| false |How many points should be added to the history.

#### Unban

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|type|BanType|true| For which type the player should unbanned.
|reason|String|false| Why the player wille be unbanned
|message|String| false |An extra message for this unban.
|staff|String| true |From who the player is unbanned (Use a uuid for a unban by a player).
|points|Integer| false |How many points should be withdrawn from the history.

#### Warn

##### Warn with a template
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reasonid|Integer/String|true| The id of the template.
|message|String| false |An extra message for this ban.
|staff|String| true |From who the player is banned (Use a uuid for a kick by a player).

##### Warn with a custom reason
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|reason|String|true| Why the player wille be banned.
|message|String| false |An extra message for this kick.
|staff|String| true |From who the player is kicked (Use a uuid for a kick by a player).
|points|Integer| false |How many points should be added to the history.

#### denyReports

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.

#### processOpenReports

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|staff|String/UUID/Integer|true|The staff which is processing all reports.

#### sendMessage

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|message|String|true|The message which should the player receive.

#### connect

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|server|String|true|To which server the player should be connected.

#### executeCommand

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|command|String|true|A command which the player should execute.

#### hasPermission

For checking permissions of a offline player, it required and supported permission system.

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|player|String/UUID/Integer|true|The name, uuid or id of the player.
|permission|String|true|The permission which should checked.