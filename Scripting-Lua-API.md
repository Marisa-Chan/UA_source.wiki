### Main functions of script called by game:
* `init(timestamp)` - called on script init. No return.
* `update(timestamp, deltaTime)` - called on update. No return.
* `makesave()` - called on save game. Must return string with small lua script that will be executed on game loading (for restore variable states and etc)

## Script packages:

### System:
* `RunScript(scriptName)` - Load and run another lua script