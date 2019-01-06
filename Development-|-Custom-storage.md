Use the [DKBansStorage](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/storage/DKBansStorage.java) interface for implementing a new custom storage.

You can implement every storage option to DKBans, [see here](https://github.com/DevKrieger/DKBans/wiki/Storage-setup) our default storages.


### Set a storage

```
BanSystem.getInstance().setStorage(YourStorage);
```

### Storage examples
* [Sql (SQLIte/MariaDB)](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/storage/sql/SQLDKBansStorage.java)
* [MongoDB](https://github.com/DevKrieger/DKBans/blob/master/bansystem-lib/src/main/java/ch/dkrieger/bansystem/lib/storage/mongodb/MongoDBDKBansStorage.java) 