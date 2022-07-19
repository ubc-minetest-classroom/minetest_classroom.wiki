# Schematic System
Realms can be exported to schematic files using the command `/realmSchematic <ID>` where `<ID>` is the ID of the realm. Alongside the schematic file is a configuration file that tells the realm system how to import the schematic into a new realm. 

## Configuration File Properties
* author
* name
* format
* spawn_pos_x
* spawn_pos_y
* spawn_pos_z
* schematic_size_x
* schematic_size_y
* schematic_size_z
* schematic_table_name : (Optional; If set, this table will be used to call the following functions)
* teleport_in_function_name: (Optional; If set, this function under the above table will be called when players teleport into the realm, with the following parameters: (Realm, player) )
* teleport_out_function_name: (Optional; If set, this function under the above table will be called when players teleport into the realm, with the following parameters: (Realm, player) )
* realm_create_function_name : (Optional; If set, this function under the above table will be called when the realm is created, with the following parameter: (Realm) )
* realm_delete_function_name: (Optional; If set, this function under the above table will be called when the realm is deleted, with the following parameter: (Realm) )

# Realm Privileges
Privileges can be whitelisted so that they can be assigned to a realm in the `realmPrivilegeWhitelist.conf` file found in the root directory of the world. By default, it looks like the following:

`interact = true`

`fly = true`

`noclip = true`

`fast = true`

`give = true`
