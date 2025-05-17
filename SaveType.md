This plugin saves either to SQLite or MySQL.
All item information like custom names, lore, enchantments, attributes and unbreakable tag's are all saved to the database. This also included any modded items.

### SQLite:

1. For SQLLite it will create a **database.db** in your bank folder.
2. Complete.

### MySQL:

1. To use mysql change the **Bank.SaveType** in your **config.yml**
2. Edit the **mysql.yml** with your mysql settings. (If incorrect it will switch to sqlite)
3. If using exp/money/loan interest, make sure to set one server to be the main for each, these will handle the offline interests.
4. Complete.

### MongoDB:

1. To use mysql change the **Bank.SaveType** in your **config.yml**
2. Edit the **mongodb.yml** with your mongodb settings. (If incorrect it will switch to sqlite)
3. If using exp/money/loan interest, make sure to set one server to be the main for each, these will handle the offline interests.
4. Complete.

### Structure:

Both MySQL and SQLite will create the same table and data structure.

- bank_info_type holds the unique id for each player data class
- bank_player_info holds the players data held by the uuid and unique class id index, data is stored as json
- bank_player_lock stores if a player is currently loaded on a server, note that if a server crashes it won't reset this.
- bank_uuids holds an updated list for uuid -> name and vise versa storage

Mongodb follows the same naming structure but is obviously not compatible to be directly extracted into sql systems.

### Locked/Loading

If a player encounters the locked/loading message, this is because their account data wasn't released by another server before they loaded in.
This can happen if they switch servers too fast before the previous server saves.
The account will automatically unlock after 10 seconds.

### Converting SaveType

Follow the footsteps to convert to/from sqlite/mysql/mongodb.

1. Edit **mysql.yml** or **mongodb.yml** values to your database values
2. Read **convert.yml** and set Convert.Confirm to true
3. Restart server do not reload!
4. Server will convert, note players may not join whilst it is converting.

#### Example:

Converting from sqlite to mysql.

config.yml

```
Bank:
  Save:
    # SaveType of the plugin: SQLITE, MYSQL, MONGODB
    # MONGODB requires the MongoDB loader plugin https://dev.bukkit.org/projects/mongodb-loader
    Type: SQLITE
```

convert.yml

```
Convert:
# Read below, and then set to true to convert SaveTypes.
  # Ensure mysql.yml and all relevant files are correct before proceeding.
  # Note this cannot be done on /bank reload, a complete server restart is recommended.
  # Bank will kick all players until completed.
  Confirm: true
  To:
    # config.yml and convert.yml SaveTypes must be different! config.yml will automatically change after conversion.
    # If you are wanting to convert to MYSQL set this to 'MYSQL', and config.yml to 'SQLITE'.
    # If you are wanting to convert to SQLITE set this to 'SQLITE', and config.yml to 'MYSQL'
    Savetype: MYSQL
```
