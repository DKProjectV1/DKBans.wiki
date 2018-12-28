# How to create a banreason

Creating a banreason in DKBans is really easy.

All you have to do is copy and customize the following section:
  '1':
    name: hacking
    display: '&4Hacking'
    permission: dkbans.ban.reason.hacking
    aliases:
    - hacks
    - hacker
    hidden: false
    historytype: NETWORK
    points:
      points: 30
      divider: 0.0
    durations:
      '1':
        type: NETWORK
        time: 30
        unit: DAYS
      '2':
        type: NETWORK
        time: 60
        unit: DAYS
      '3':
        type: NETWORK
        time: 90
        unit: DAYS
      '4':
        type: NETWORK
        time: -1
        unit: DAYS