# Commands
Use with `/kismet <command>`. `<>` denotes required, `[]` denotes optional.

## Operator Commands
All commands under this list require operator status to be run.

| Command           | Description 
| ----       | ----        
| `block <item>`    | Adds `item` into the target blacklist
| `pardon <item>`   | Removes `item` from the target blacklist
| `block <item>`    | Adds `item` as a forced target (whitelist)
| `pardon <item>`   | Removes `item` from the forced target list
| `refresh`         | Forces the target library to recompile. This happens automatically when mod configs are changed
| `dump <list>`     | Creates `kismet(timestamp).txt` on the game directory will all items currently on `<list>` (either `database` or `library`)
| `serverOnlyReset` | Resets the target database without subtype unfolding, avoiding network load but leading to a more limited target database

### Ingame only commands
Commands listed here can only be run ingame from a player entity with operator status.

| Command    | Description 
| ----       | ----        
| `reset`    | Resets the target database (required after recipe and/or mod changes) 
| `block`    | Adds the currently help item to the target blacklist                                
| `pardon`   | Removes the currently help item from the target blacklist 
| `force`    | Adds the currently help item as a forced target (whitelist)                       
| `unforce`  | Removes the currently help item from the forced target list                        

## Other commands
| Command | Description 
| ----    | ----
| `help`  | Shows a list of the possible commands and a link to this page!
| `stats` | Shows a listing of the number of registered targets and their categories