The planned design for the project, containing a detailed description of all planned features, how those features will be implemented, and documentation of all the code.

##### Table of Contents:
[Directory Structure](#directory-structure)  
[Configuration Data](#configuration-data)  
[Node Modules](#node-modules)  
[Module - App Manager](#app-manager)  
[Module - Profile Manager](#profile-manager)  
[Module - Mod Manager](#mod-manager)  
[Module - Logger](#logger)  
[Custom Events](#custom-events)  
[User Stories](#user-stories)  

## Directory Structure
- app.js
- package.json
- README.md
- view/
  - js/
  - css/
  - fonts/
  - img/
  - html files
- lib/
  - AppManager.js
  - ProfileManager.js
  - ModManager.js
  - Logger.js
  - helpers.js
- data/
  - lmm_config.json
  - lmm_profiles.json
  - lmm_log.txt
- tests/

## Configuration Data
`modlistPath` The path to Factorio's modlist.json file  
`modDirectoryPath` The path to Factorio's mod directory  
`factorioDataPath` The path to Factorio's data directory (contains the base mod)  
`factorioExePath` The path to the Factorio executable  
`debug` Whether debug functionality is set for the application (such as showing console)  
`xLoc` X location of the application window  
`yLoc` Y location of the application window  
`width` Width of the application window  
`height` Height of the application window  
`minWidth` Minimum width for the application window  
`minHeight`  Minimum height for the application window

## Modules
#### Node Modules:
`jszip:` Required, used to parse zip files mods are packaged in.  
`request`: Required, used to communicate with Factorio's mod portal API.  
`moment`: Perhaps not required, used for easier date and time handling.  

#### App Manager:
Responsible for information needed globally in the application, and for application meta-data.

##### Variables:
`config`: An object containing the application's configuration  
`configPath`: Path to the application's config.json file  

##### Methods:
`loadConfig(configPath)`
- `configPath` Path to application config.json file

Loads the configuration file and returns the resulting config object, or null if error.

`saveConfig(configPath, config)`
- `configPath` Path to save application config.json file
- `config` Application config object

Saves application configuration, returns true or false on success.

`buildAppConfig(appDataPath, electronDialog, screenWidth, screenHeight)`
- `appDataPath` Location of user's application data directory
- `electronDialog` Instance of Electron's dialog object
- `screenWidth` Screen width of user's monitor
- `screenHeight` Screen height of user's monitor

Creates all of the configuration variables needed by the application. Attempts to automatically find necessary file paths, but uses electron dialog to get the paths from user if it can't find them.

`loadPackageFile(packagePath)`
- `packagePath` Path to the application's package.json file

Loads the application's package.json file.

Returns an object containing the parsed JSON, or null if error.

`fetchLatestRelease()`

Loads the latest release off of the Github repository.

Returns an object containing the parsed JSON of the release info, or null if error.

`startGame(gameExePath)`
- `gameExePath` Full path to the game's exe file

Spawns a process (not tied to the application) that runs the provided executable file.

Returns true or false based on success.

#### Profile Manager:

#### Mod Manager:

#### Logger:
Handles saving data to the log file.  

Saves logs in the following format:  
'${timestamp} | ${debugLevel} | ${message}'   
If a data object is sent to the log function, each item is printed on an individual line after the initial line, in the format:  
'${key/index} : ${value}'

##### Variables:
`logPath` Where to save log entries for the application.  
`debugLevel` What debug level the application is set to, determines what logs get saved. Values are:
- 0 - Debug, save everything
- 1 - Informative, messages such as program flow and events
- 2 - Warning, something went wrong but won't affect overall program flow
- 3 - Error, something went wrong and could hamper application or affect data
- 4 - Critical, something went really wrong and application can't continue

##### Methods:
`log(level, message [,data])`
- `level` The debug level of the error message
- `message` A string describing the log
- `data` Optional, an object or array to list for the log entry

Returns true or false based on success.

`setLogPath(path)`
- `path` The location that the logger will save the log file to.

Returns true or false based on success.

`getLogPath()`  

Returns a string representing the path to log file.

`setDebugLevel(level)`
- `level` The debug level to be used by the logger.

Returns true or false based on success.

`getDebugLevel()`

Returns the current debug level being logged.

`getLogFile()`

Returns a string containing the contents of the log file, or null on error.

`clearLogFile()`

Deletes everything in the log file, but doesn't delete the log file itself.

Returns true or false based on success.

## Custom Events
Events will be planned out more thoroughly later. We've been using the ipc modules in a most unwieldy way

## User Stories
- [ ] I should be able to view my installed mods  
- [ ] I should be able to browse and download mods on the online portal  
- [ ] I should get notified when one of my installed mods has an update available, and have the option of letting the app update them automatically  
- [ ] I should be notified if a mod is missing a required dependency  
- [ ] I should be able to download all dependencies for a mod  
- [ ] I should be able to set which mods are enabled as a profile and easily swap between profiles