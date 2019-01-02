In DKBans you are able to configure template reasons for your staff members.

### Create reasons
* [Ban reasons]()
* [Report reasons]()
* [Warn reasons]()
* [Kick reasons]()

***

### Ban reason setup

* ``id`` The unique id of your reason template (/ban <player <reasonId>).
* ``name`` The name of your template.
* ``display`` Which will be displayed for staff members and banned players (reason).
* ``permission`` Your staff member needs this permission to ban a player with this reason.
* ``aliases`` Aliases for this ban reason.
* ``hidden`` If this reason is hidden (Not using it / disabled).
* ``historytype`` The count of bans and mutes ist taken from this history for calculating next ban duration(CHAT or NETWORK).
* ``points`` This is only used for the POINTS ban mode.
  * ``points`` How many points will be added to the players history.
  * ``divider`` For calculating next duation the system will divide the points with this divider.
* ``durations`` The duration for the next ban (Only TEMPLATE mode).
  * ``type`` For which type the player will be banned (NETWORK or CHAT).
  * ``time`` How long the player will be banned.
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
    points:
      points: 30
      divider: 0.0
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
```
***


### Report reason setup


***


### Warn reason setup


***


### Kick reason setup





# How to create a banreason

Creating or customizing a banreason in DKBans is really easy.

In the ban-reason.yml, there are a lot of reasons preconfiguered. 
To customize one you need to change the settings:

Italics are examples.

**1.** Change the ID of the reason: _'1'_ or _'2'_ etc.

**2.** Change the name of the reason: _Hacking_ or _Teaming_ etc.

**3.** Change the permission to ban a player for the reason: _yournetwork.reason_ or _yournetwork.ban.reason_

-> Your staff members will need the permission to ban a player for that reason

**4.** Change the aliases: _hax_ or _hacking_

**5.** Change the historytype: _NETWORK_

**6.** Change the duration:

**6.1** Change the ID of the bantime: _'1'_ or _'2'_ etc.

-> If a player get banned the first time, he will be banned for the configuered time in '1', the second time for the
configured time in '2' and so on...

**6.2** Change the time: _30_ or _60_

**6.3** Change the unit: _DAYS_, _MINUTES_ etc.

If you want to ban a player permanently, use _-1_ in "time"

You're done!

To add a new reason or more than preconfigured, copy and paste the sections and customize it.

