Below is the structure of a classroom metadata table and lists all the information that can be associated with a classroom.

```
{
    Name = name,
    ID = Realm.realmCount + 1,
    StartPos = { x = 0, y = 0, z = 0 },
    EndPos = { x = 0, y = 0, z = 0 },
    SpawnPoint = { x = 0, y = 0, z = 0 },
    PlayerJoinTable = {}, -- Table should be populated with tables as follows {{tableName=tableName, functionName=functionName}}
    PlayerLeaveTable = {}, -- Table should be populated with tables as follows {{tableName=tableName, functionName=functionName}}
    RealmDeleteTable = {}, -- Table should be populated with tables as follows {{tableName=tableName, functionName=functionName}}
    Permissions = {},
    PermissionsOverride = {},
    MetaStorage = {}
}
```
