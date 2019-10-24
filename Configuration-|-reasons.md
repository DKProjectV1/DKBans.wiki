In DKBans you are able to configure template reasons for your staff members.

### Create reasons
* [Ban reasons](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-reasons#ban-reason-setup)
* [Report reasons](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-reasons#report-reason-setup)
* [Warn reasons](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-reasons#warn-reason-setup)
* [Kick reasons](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-reasons#kick-reason-setup)
* [Unban reasons](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-reasons#unban-reason-setup)
* [Finished reason templates](https://github.com/DevKrieger/DKBans/wiki/Configuration-%7C-reasons#finished-reason-templates)

***

### Ban reason setup

* ``id`` The unique id of your reason template (``/ban <player <reasonId>``).
* ``name`` The name of your template.
* ``display`` Which will be displayed for staff members and banned players (reason).
* ``permission`` Your staff member needs this permission to ban a player with this reason.
* ``aliases`` Aliases for this ban reason.
* ``hidden`` If this reason is hidden (Not using it / disabled).
* ``historytype`` The count of bans and mutes ist taken from this history for calculating next ban duration(CHAT or NETWORK).
* ``durations`` The duration for the next ban (Only TEMPLATE mode).
  * ``type`` For which type the player will be banned (NETWORK or CHAT).
  * ``time`` How long the player will be banned (Use -1 for permanently).
  * ``unit`` Which unit will be taken for calculating your time (DAYS, HOURS, MINUTES or SECONDS).
* ``points`` This is only used for the POINT ban mode (Advanced).
  * ``points`` How many points will be added to the players history.
  * ``divider`` For calculating next duation the system will divide the points with this divider.
  * ``durations`` Durations for the point mode (Use as key how many points are required for this reason).
    * ``type`` For which type the player will be banned (NETWORK or CHAT).
    * ``time`` How long the player will be banned (Use -1 for permanently and -2 to use the point calculator).
    * ``unit`` Which unit will be taken for calculating your time (DAYS, HOURS, MINUTES or SECONDS).
```
reasons:
  '1':
    name: Hacking
    display: '&4Hacking'
    permission: dkbans.ban.reason.hacking
    aliases:
    - hacks
    - hacking
    hidden: false
    historytype: NETWORK
    durations:
      '1':
        type: NETWORK
        time: 7
        unit: DAYS
      '2':
        type: NETWORK
        time: 30
        unit: DAYS
      '3':
        type: NETWORK
        time: 90
        unit: DAYS
      '4':
        type: NETWORK
        time: 365
        unit: DAYS
      '5':
        type: NETWORK
        time: -1
        unit: DAYS
    points:
      points: 30
      divider: 0.0
      durations:
        '0':
          type: NETWORK
          time: 30
          unit: MINUTES
        '20':
          type: NETWORK
          time: -2
          unit: DAYS
    properties:
      MyProperty: Hey
      AnotherProperty: 10
```
***


### Report reason setup
* ``id`` The unique id of your reason template (``/ban <player <reasonId>``).
* ``name`` The name of your template.
* ``display`` Which will be displayed for staff members and banned players (reason).
* ``permission`` Your staff member needs this permission to ban a player with this reason.
* ``aliases`` Aliases for this ban reason.
* ``hidden`` If this reason is hidden (Not using it / disabled).
* ``forbanreason`` For which ban reason template the player will be get banned when a staff member the report accepted.
* ``properties`` Properties are used for extension plugins to save data in a reason template.
```
reasons:
  '1':
    name: hacking
    display: '&4Hacking'
    permission: dkbans.report.reason.hacking
    aliases:
    - hacks
    - hacker
    hidden: false
    forbanreason: 1
    properties:
      MyProperty: Hey
      AnotherProperty: 10
```

***


### Warn reason setup

* ``id`` The unique id of your reason template (``/ban <player <reasonId>``).
* ``name`` The name of your template.
* ``display`` Which will be displayed for staff members and banned players (reason).
* ``permission`` Your staff member needs this permission to ban a player with this reason.
* ``aliases`` Aliases for this ban reason.
* ``hidden`` If this reason is hidden (Not using it / disabled).
* ``points``
  * ``points``How many points will be added to the players histor (only used for the POINTS ban mode).
  * ``type``The history type for adding the points (NETWORK or CHAT)
* ``autoban`` For calculating next duation the system will divide the points with this divider.
  * ``count`` How many warnings from this reason are needed to ban this player automatically.
  * ``banid`` For which ban reason template the player will be banned when he reached the automatically ban count.
* ``properties`` Properties are used for extension plugins to save data in a reason template.
```
reasons:
  '1':
    name: Provokation
    display: '&4Provokation'
    permission: dkbans.ban.reason.warning
    aliases:
    - provocation
    - provo
    hidden: false
    points:
      points: 1
      type: NETWORK
    autoban:
      count: 3
      banid: 5
    properties:
      MyProperty: Hey
```

***


### Kick reason setup

* ``id`` The unique id of your reason template (``/ban <player <reasonId>``).
* ``name`` The name of your template.
* ``display`` Which will be displayed for staff members and banned players (reason).
* ``permission`` Your staff member needs this permission to ban a player with this reason.
* ``aliases`` Aliases for this ban reason.
* ``hidden`` If this reason is hidden (Not using it / disabled).
* ``points`` How many points will be added to the players histor (only used for the POINTS ban mode).
* ``properties`` Properties are used for extension plugins to save data in a reason template.

```
reasons:
  '1':
    name: provocation
    display: '&4Provocation'
    permission: dkbans.kick.reason.provocation
    aliases:
    - provocation
    - provo
    hidden: false
    points: 2
    properties:
      MyProperty: Hey
      AnotherProperty: 10
```
***

### Unban reason setup

* ``id`` The unique id of your reason template (``/ban <player <reasonId>``).
* ``name`` The name of your template.
* ``display`` Which will be displayed for staff members and banned players (reason).
* ``permission`` Your staff member needs this permission to ban a player with this reason.
* ``aliases`` Aliases for this ban reason.
* ``hidden`` If this reason is hidden (Not using it / disabled).
* ``notforbanid`` You can only use this reason, when a player is not banned for this ban reason.
* ``bantype`` Wich bantype you can unban (ALL, NETWORK or CHAT);
* ``points`` (only used for the POINTS ban mode).
  * ``remove`` How many points will be removed from the player history.
    * ``points`` How many points.
    * ``all`` Should be all points removed, which are added by the last ban.
  * ``maximal`` How many points can a player maximal have to use this reason.
  * ``divider`` With this option you can divide all points from the last ban.
* ``duration`` 
  * ``divider`` The last ban duration will be divided.
  * ``remove`` How many time will be removed from the ban duration.
  * ``maximal`` How long can a player maximal be banned, to use this reason.
* ``properties`` Properties are used for extension plugins to save data in a reason template.

```
reasons:
  '1':
    name: falseban
    display: False ban
    permission: dkbans.unban.reason.falsban
    aliases:
    - 'false'
    hidden: false
    notforbanid: []
    bantype: ALL
    points:
      remove:
        points: 0
        all: true
      maximal: 120
      divider: 0.0
    duration:
      divider: 0.0
      remove:
        time: -1
        unit: DAYS
      maximal:
        time: -1
        unit: DAYS
    properties:
      MyProperty: Hey
      AnotherProperty: 10
```
***


### Finished reason templates

Finished reason templates which are used and created from different networks. 

* //add

