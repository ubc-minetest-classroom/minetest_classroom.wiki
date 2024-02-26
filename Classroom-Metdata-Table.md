Below is the structure of a classroom metadata table and lists all the information that can be associated with a classroom.

```
classroom = {
    Name = <string_value>,
    ID = <integer_value>,
    StartPos = { x = <integer_value>, y = <integer_value>, z = <integer_value> },
    EndPos = { x = <integer_value>, y = <integer_value>, z = <integer_value> },
    SpawnPoint = { x = <integer_value>, y = <integer_value>, z = <integer_value> },
    PlayerJoinTable = {},
    PlayerLeaveTable = {},
    RealmDeleteTable = {},
    Permissions = {},
    PermissionsOverride = {},
    MetaStorage = {}
}
```

### `classroom.Name`

<string_value> - The user-defined classroom name or defaults to "Unnamed Classroom".

### `classroom.ID`

<integer_value> - A unique ID assigned to the classroom that auto-increments (e.g., `Realm.realmCount + 1`)

### `classroom.StartPos`

{ x = <integer_value>, y = <integer_value>, z = <integer_value> } - A Minetest-formatted position table containing integer values for x, y, and z that define the starting position corner of the classroom. The values for x, y, and z are the minimum values for the classroom and the classroom walls are generated at these values.

### `classroom.EndPos`

{ x = <integer_value>, y = <integer_value>, z = <integer_value> } - A Minetest-formatted position table containing integer values for x, y, and z that define the ending position corner of the classroom. The values for x, y, and z are the maximum values for the classroom and the classroom walls are generated at these values.

### `classroom.SpawnPoint`

{ x = <integer_value>, y = <integer_value>, z = <integer_value> } - A Minetest-formatted position table containing integer values for x, y, and z that define the spawn point for the classroom. The spawn point is where players are placed when they join the classroom.

### `classroom.PlayerJoinTable`

<table_value> - Table should be populated with tables as follows {{tableName=tableName, functionName=functionName}}

### `classroom.PlayerLeaveTable`

<table_value> - Table should be populated with tables as follows {{tableName=tableName, functionName=functionName}}

### `classroom.RealmDeleteTable`

<table_value> - Table should be populated with tables as follows {{tableName=tableName, functionName=functionName}}

### `classroom.Permissions`

<table_value> - 

### `classroom.PermissionsOverride`

<table_value> - 

### `classroom.MetaStorage`

<table_value> - A table that can hold additional metadata information to be associated with the classroom that is not related to the core classroom system.




