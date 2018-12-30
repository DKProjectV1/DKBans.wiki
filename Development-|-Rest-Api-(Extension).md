The json rest api extension is an api which allows you to integrate external systems (Not on your Minecraft server) to DKBans.



## Authentication
To authenticate on a rest api server, it requires an access token. Access tokens can be set in the DKBans config.

The authentication goes over http headers, use as key "access-token" and as value your custom token (Set in the config).

### Network information 
Get information about you network, network statistics and the online count.

### Request
Destionation: https://domain.com/networkinfo/

| Parameter | Type | Required| Description
| --- | --- | --- |--- |
|| ||

### Response
//add

## Chatlogs
Get chatlogs from your server.

### Request
Destionation: https://domain.com/chatlog/

| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|server|String|false | The name of this server.
|player|String/UUID/iÎnteger|false | The name, uuid or id of a player.
|allowed|Boolean|false | Only allowed or blocked messages.
|filter|FilterType(String) |false | Only message which are blocked by this filter type.
|from|Long/Big integer |false | Only messages which are newer than this time.
|to|Long/Big integer |false | Only messages which are older than this time.

### Response
//add

## Filter
Get, create or delete fitlers.

### Available actions (?action=)
| Parameter |  Description
| --- | --- | 
|list|List all filters
|create|Create a new chat filter
|delete|Delete a chat filter

### Request
Destionation: https://domain.com/filter/

#### List filters
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
||||

#### Cerate Filter
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|type |FilterType |true |The type of the filter (Message/Command etc.).
|message |String |true |The word which should blocked.
|operation |FilterOperation |false |The message check operation (Contains, equals etc.).

#### Delete Filter
| Parameter | Type | Required| Description
| --- | --- | --- | --- |
|id |Integer |true |The id of the filter

### Response
//add

