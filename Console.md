## Accessing
Run Gateway to Legend in a console of your choice, as follows: `GatewayToLegend.exe -d` or `GatewayToLegend.exe --debug`. Doing so will activate debug mode, which will let you press `~` in the overworld, bringing up the command prompt.

## Commands
* `noclip` - Activate noclip mode; cannot be harmed, walk through collision
* `invincible` - Gives you invincibility for 10 seconds
* `teleport x,y` - Teleports the player to the tile at `x,y`, from `0,0` to `19,14`. 
* `opendoors` - Opens all doors. 
* `closedoors` - Closes all doors.
* `fps x` - Temporarily sets the maximum FPS to `x`, or 30 if `x` is less than 30. If `x` is 0, it turns off the FPS limit. 
* `hurt x` - Hurts the player by `x` points. If `x` is negative, it heals the player instead.
* `execscript x` - Loads the script stored in line `x - 1` of the current map-pack's script file, and executes it.
* `particles` - Summons test particle effects.