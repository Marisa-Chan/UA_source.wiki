### Main functions of script called by game:
* `init(timestamp)` - called on script init. No return.
* `update(timestamp, deltaTime)` - called on update. No return.
* `makesave()` - called on save game. Must return string with small lua script that will be executed on game loading (for restore variable states and etc)

## Script packages:

### System:
* `RunScript(scriptName)` - Load and run another lua script

### World:
* `Handle` - world handle used in functions call
* `IsRoboMapOpen(Handle)` - return is map window opened (needed for tutorial scripts)
* `ExitTutorialWindow(Handle)` - show exit tutorial window
* `GetGates(Handle)` - return gates info table
* `GetPowerStations(Handle)` - return power stations info table
* `GetSectorInfo(SectorHandle)` - return info table of sector handle
* `GetSector(Handle, x, y)` - return sector handle
* `IsInRoboGun(Handle)` - return if player sitting in Host station gun
* `GetUserUnit(Handle)` - get user-controlled Bact handle
* `GetUserRobo(Handle)` - get user-controlled Host-Station handle
* `GetUnits(Handle)` - get table of global unit handles
* `StartIterateUnits(Handle)` - start iterating of global units. Return iterator that must be free after use and first unit handle.

