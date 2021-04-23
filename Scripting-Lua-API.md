1. To load lua script place: `lua_script   = scriptname.lua` into `begin_level` block of level
2. Place lua script into `res` dir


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
* `StartIterateUnits(Handle)` - start iterating of global units. Return UnitIter that must be free after use and first unit handle.

### UnitIter:
* `Next(UnitIter)` - iterate to next and return unit handle or **nil** on end
* `Free(UnitIter)` - free UnitIter
* `Get(UnitIter)` - get current unit handle

### Bact:
* `GetStatus(Handle)` - get status of unit
* `GetVehicleId(Handle)` - get vehicle ID of unit
* `GetOwner(Handle)` - get owner of unit
* `GetType(Handle)` - get type of unit
* `StartIterateKids(Handle)` - start iterating of kids units. Return UnitIter that must be free after use and first unit handle.
* `GetKids(Handle)` - return table with kid units handles
* `GetPSector(Handle)` - get sector handle below of unit
* `STATUS_NOPE`
* `STATUS_NORMAL`
* `STATUS_DEAD`
* `STATUS_IDLE`
* `STATUS_CREATE`
* `STATUS_BEAM`
* `TYPE_NOPE`
* `TYPE_BACT`
* `TYPE_TANK`
* `TYPE_ROBO`
* `TYPE_MISSLE`
* `TYPE_ZEPP`
* `TYPE_FLYER`
* `TYPE_UFO`
* `TYPE_CAR`
* `TYPE_GUN`
* `TYPE_HOVER`





***
## Gates info record
* `sector` - handle of sector
* `mbstatus`
* `keysectors` - table with sector handles

## Power station record
* `sector` - handle of sector
* `power`
* `effpwr`

## Sector info fields
* `owner`
* `w_type`
* `x`
* `y`
* `type_id`
