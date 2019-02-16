The standard configuration file, for configuration reasons see here.

### Index

* [BungeeCord settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#bungeecord-settings)
* [Storage settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#storage-settings)
* [Ban settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#ban-settings)
* [Unban settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#unban-settings)
* [Kick settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#kick-settings)
* [Report settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#report-settings)
* [Warning settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#warning-settings)
* [Ipban settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#ipban-settings)
* [Player settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#player-settings)
* [Chat settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#chat-settings)
* [Tabcomplete settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#tabcomplete-settings)
* [Auto broadcast settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#auto-broadcast-settings)
* [Joinme settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#joinme-settings)
* [Date format settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#date-format-settings)
* [Command settings](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-config.yml/#command-settings)

***

### BungeeCord settings

If you have install DKBans on a spigot or bukkit server which is in a BungeeCord network, enable this option on all your spigot servers. You do not have to enable this option on your BungeeCord proxy server.

Example:
```
bungeecord: false
```

***

### Storage settings
Which storage DKBans should use, [see here](https://github.com/DevKrieger/DKBans/wiki/Storage-setup) for more informations

Example:
```
storage:
  type: MYSQL
  folder: plugins\DKBans\data\
  host: localhost
  port: '3306'
  user: root
  ssl: false
  password: password
  database: DKBans
  mongodb:
    authentication: true
    authdb: test
    srv: true
```

***

### Ban settings

Which ban mode should be used for banning players.

| Mode  | Description |
| ------------- | ------------- |
| TEMPLATE |For banning players by an template which is configured in your ban-reasons.yaml. A template specify the duration of a ban. You are able to say, when the player was banned once, ban him for 20 days, if he has more then one ban, ban him for 30 days.
| POINT |The point mode will caculate the best ban duration, [See here]()|
| SELF |Ban a player with a custom time for any player (The normal ban way).|

* ``points`` Settings for the point ban mode.
  * ``separate.chatandnetwork`` Should chat and network points be separated.
  * ``chat`` Settings for a chat ban.
    * ``duration`` How long one ban point is.
    * ``permanently`` How many points are needed to be permanently banned.
  * ``network`` Settings for a network ban.
    * ``duration`` How long one ban point is.
    * ``permanently`` How many points are needed to be permanently banned.

Example:
```
ban:
  mode: TEMPLATE
  points:
    separate:
      chatandnetwork: true
    chat:
      duration:
        time: 3
        unit: HOURS
      permanently: 200
    network:
      duration:
        time: 1
        unit: DAYS
      permanently: 80
```

***

### Unban settings

Which ban mode should be used for unbanning players.

| Mode  | Description |
| ------------- | ------------- |
| TEMPLATE |Still in development.|
| SELF |Unban a player (The normal unban way).|


Example:
```
unban:
  mode: SELF
```

***

### Kick settings

Which kick mode should be used for kicking players.


| Mode  | Description |
| ------------- | ------------- |
| TEMPLATE |Kick a player for a configured reason (You are able to add points for the ban points more)|
| SELF |Kick a player for a custom reason (The normal kick way).|

Example:
```
kick:
  mode: SELF
```

***

### Report settings

Settings for the report system.

Which report mode should be used for reporting players.

| Mode  | Description |
| ------------- | ------------- |
| TEMPLATE |Report a player for a configured reason (You are able to set a ban id, the staff can accept this report an the player will automatically get banned)|
| SELF |Report a player for a custom reason (The normal report way).|
 
* ```controls``` If the staff, which is processing the report has accept or deny buttons.
* ```delay``` How long it goes until a report timed out.
* ```autocommand``` Auto commands which should automatically be runned when a staff is processing a report.
  * ```onproxy``` Should commands be executed on proxy server (only Bungee Cord).
  * ```enter``` Run this commands on taking a report.
  * ```exit``` Run this commands on deny or accepting a report.

Example:
```
report:
  mode: TEMPLATE
  controls: true
  delay: 900000
  autocommand:
    onproxy: false
    enter:
    - tp [player]
    exit:
    - spawn
```
### Warning settings

***

Settings for the warning system.

Which warning mode should be used for warning players.

| Mode  | Description |
| ------------- | ------------- |
| TEMPLATE |Warn a player for a configured reason (You are able to configure auto banning by an amount of warnings).|
| SELF |Warn a player for a custom reason (The normal warn way).|

* ```staffname``` When a player gets auto banned by the warning system, which staff name should be taken.
* ```autoban``` When a player gets automatically banned from the warning system.
  * ```count``` How many warnings a player needs for getting automatically banned.
  * ```banforlastreason``` Should the player be banned for the last warning reason.
  * ```reason``` For which reason the player will be banned (Only when the last reason option is disabled).
  * ```duration``` How long the player will be banned (Only when the last reason option is disabled).
  * ```points``` How many points will be added to the player history.
  * ```type``` For which type the player will be banned.
```
warn:
  mode: TEMPLATE
  staffname: WarnManager
  autoban:
    count: 5
    banforlastreason: true
    reason: Warns
    duration:
      time: 30
      unit: DAYS
    points: 20
    type: NETWORK
```
***

### Ipban settings
Settings for the ip banning system (AltManager)

* ```reason``` For which reason the player will be banned, when he is joining with a blocked ip.
  * ```duration``` How long the player will be banned
  * ```reason``` For which reason (displaying)
  * ```staff``` When a player gets auto banned by the ip blocking system, which staff name should be taken.
  * ```points``` How many points will be added to the player history.
* ```onban```
  * ```enabled``` Wwhen a player gets normal banned, should also his ip get banned.
  * ```duration``` How long this ip will be banned.

Example:
```
ipban:
  reason:
    duration:
      time: 365
      unit: DAYS
    reason: AltAccount
    staff: AltManager
    points: 40
  onban:
    enabled: true
    duration:
      time: 24
      unit: HOURS
```
***

### Player settings

Settings for players.

* ```onjoin``` Information which will be displayed on joining.
* ```saveip``` Save ips of players (Be careful in eu countries).
* ```save.onlinesession``` Save online session from players.
* ```color```
  * ```liveupdate``` Live updating of players colors (permission checking).
  * ```default``` The color for players with non permissions.
  * ```console``` The color for non staff players (Console, AltManager etc.)
  * ```color``` A list of all player colors. A player needs the permission to have this color (Permission:Color).
Example:
```
player:
  onjoin:
    chatclear: true
    teamchatinfo: true
    reportinfo: true
    reportsize: true
  saveip: true
  save:
    onlinesession: true
  color:
    liveupdate: true
    default: '&8'
    console: '&4'
    colors:
    - dkbans.color.admin:&4
    - dkbans.color.developer:&b
    - dkbans.color.mod:&c
    - dkbans.color.supporter:&9
    - dkbans.color.builder:&3
    - dkbans.color.youtuber:&5
    - dkbans.color.premium:&6
```

***

### Chat settings
All settings for the player chat and filters.

* ```block.plugin``` If the plugin command should be blocked.
* ```delay``` The chat delay in seconds.
* ```filter```
  * ```enabled``` Are auto chat filters enabled.
  * ```autoban
    * ```enabled``` Is automatically banning enabled.
    * ```count``` How many checks a player needs to get automatically banned from the filter.
    * ```banid``` For which reason the player will be get banned (In the ban-reasons.yml).
* ```log```
  * ```enabled``` Is chat logging enabled.
  * ```autodelete```Automatically deletion of old chat logs.
Example:
```
chat:
  block:
    plugin: true
  delay: 500
  filter:
    enabled: true
    autoban:
      enabled: true
      count: 8
      banid:
        message: 3
        promotion: 4
  log:
    enabled: true
    autodelete:
      enabled: true
      indays: 7
```

***

### Tabcomplete settings

Settings for tab completion (For commands).

* ```block``` Should tab completion of default commands be blocked.
* ```option``` Complete options (Permission:Command).
Example:
```
tabcomplete:
  block:
    enabled: true
  options:
  - dkbans.ban:/ban
  - dkbans.kick:/kick
  - /report
  - dkbans.pplayerinfo:/playerinfo
```
***

### Auto broadcast settings

[See more](https://github.com/DevKrieger/DKBans/wiki/broadcast)

Auto broadcast settings.

* ```enabled``` Is auto broadcasting enabled.
* ```sorted``` Should the broadcast sent sorted.
* ```delay``` In which delay should the broadcast be sent.

Example:
```
autobroadcast:
  enabled: true
  sorted: true
  delay: 8
```
***

### Joinme settings

Settings for joinme.

* ```enabled``` Is joinme enabled.
* ```cooldown``` How often a player can send a join me.
* ```timeout``` How long a joinme is valid.
* ```disabledservers```
  * ```equals``` Must the server name equal this name or only contain.
  * ```list``` All disabled servers.
Example:
```
joinme:
  enabled: false
  cooldown: 120000
  timeout: 300000
  disabledservers:
    equals: false
    list:
    - lobby
```

***

### Date format settings

In which format the date and time should be displayed.

[See here](https://help.gooddata.com/cloudconnect/manual/date-and-time-format.html) all available patterns.

Example:
```
date:
  format: dd.MM.yyyy HH:mm
```

***

### Command settings

Enable or disable commands.

Example:
```
command:
  ban:
    enabled: true
  unban:
    enabled: true
  baninfo:
    enabled: true
  broadcast:
    enabled: true
  chatlog:
    enabled: true
  filter:
    enabled: true
  help:
    enabled: true
  history:
    enabled: true
  ipinfo:
    enabled: true
  joinme:
    enabled: true
  kick:
    enabled: true
  networkstats:
    enabled: true
  onlinetime:
    enabled: true
  ping:
    enabled: true
  playerinfo:
    enabled: true
  report:
    enabled: true
  reports:
    enabled: true
  resethistory:
    enabled: true
  teamchat:
    enabled: true
  tempban:
    enabled: true
  tempmute:
    enabled: true
  staffstats:
    enabled: true
  ipban:
    enabled: true
  ipunban:
    enabled: true
  warn:
    enabled: true
```