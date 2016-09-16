The planned design for the project, containing a detailed description of all planned features, how those features will be implemented, and documentation of all the code.

##### Table of Contents:
[General Plan](#general-plan)
[Directory Structure](#directory-structure)  
[Configuration Data](#configuration-data)  
[Node Modules](#node-modules)  
[Module - App Manager](#app-manager)  
[Module - Profile Manager](#profile-manager)  
[Module - Mod Manager](#mod-manager)  
[Module - Logger](#logger)  
[Custom Events](#custom-events)  
[User Stories](#user-stories)  

## General Plan
This is very mod-centric, so most functionality is defined by how they handle mods.  
Mods will be saved in the application's data folder, and on app close will move any mods currently activated to the Factorio mod directory folder. This will allow for multiple mod versions, or give users the ability to make their own edits to mods without getting overwritten if they download new versions.  
There is also the possibility for managing other files as well, such as being able to edit or swap the Factorio config, the same as mods.

The application will be a single window with multiple pages. The primary page will be the profiles page, where users can manage the profiles they have created. These profiles will save the following information:
1. Which mods are enabled (intended for users/modders)
2. Which version of installed mods to use (intended for users/modders)
2. A copy of Factorio's configuration (intended for modders)

The second page will show the installed mods. Users can see a list of mods as well as which mod versions are installed (the app will save installed mods elsewhere and put them into the mod directory when activated, allowing for multiple versions). Users will also be able to view the mod info.json file, and edit some files (at the moment, just config.json should suffice).  
Mod dependencies will also be listed, and the user will be indicated if they are missing any, and have a quick button to download them.  
If a mod has updates, that will also be indicated and a quick link provided.

The third page will show the Factorio save files. Users will be shown which mods are listed on that save, and given the option to create a profile with the mods listed.

The fourth page will show all mods on the online mod portal. Users can see which they've already downloaded, and download new ones. They will also be able to sort and filter the mods.

The fifth page will show the Factorio server list, and which mods are required for the servers. They will be given an option to create a profile with the mods listed.

The sixth page will be a configuration page, giving the user the ability to change any configuration saved by the application.

The last page will just be a simple about page.

## Directory Structure
- app.js
- package.json
- README.md
- view/
    - js/
    - css/
    - fonts/
    - img/
    - page_about.html
    - page_config.html
    - page_installedMods.html
    - page_onlineMods.html
    - page_profiles.html
    - page_saves.html
    - page_servers.html
- lib/
    - AppManager.js
    - ProfileManager.js
    - ModManager.js
    - Logger.js
    - helpers.js
- data/
    - mods/
        - mod/
            - 'mod version or tag'/
                - Mod zip file
            - 'another version or tag'/
                - Mod zip file
    - config/
        - 'Factorio config file'
        - 'Different Factorio config file'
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

`createWindow(config, screenWidth, screenHeight)`
- `config` The application's config data object  
- `screenWidth` Width of the user's screen  
- `screenHeight` Height of the user's screen  

Creates an Electron browser window based on the given configuration.

Returns a window object on success, or null on failure.

#### Profile Manager:
Responsible for managing the mod profiles.

##### Variables:
`profilePath` Full path to the json file where profile data is stored  
`modNames` A list of mod names currently installed. Used internally when handling profiles  
`profiles` Array containing the profiles  
`activeProfile` Single object that is the active profile  

##### Methods:
`loadProfiles(profilesPath)`
- `profilesPath` Path to the application's profiles.json file

Loads the file given by `profilesPath`.
If it isn't able to find the file, it will instead create a default profile.

Returns an array containing the profiles data, or null on error.

`saveProfiles(profilesPath)`
- `profilesPath` Path to the application's profiles.json file

Saves the `profiles` variables saved in the manager to the given file.

Returns true or false based on success.

`updateFactorioModList(modlistPath)`
- `modlistPath` Path to Factorio's modlist.json file

Saves the active profile info to Factorio's modlist.json file in the appropriate manner.

Returns true or false based on success.

`createProfile([name])`
- `name` Name to set for the active profile

Creates a new profile and adds it to the `profiles` variable. If name is given, sets the new profile with that name, otherwise assigns the name to some variation of 'New Profile x'
If the profile created is the only profile, sets it to active.

Returns the new profile object on success, or null on error.

`deleteProfile(name)`
- `name` Name of profile to be deleted

Attempts to delete the profile with the provided name.
If there are no profiles left after deleting, will call createProfile.

Returns true or false on success.

`setProfileActive(name)`
- `name` Name of the profile to be set active

Attempts to set the profile with the given name to active. Makes sure all other profiles are not active.

Returns true or false on success.

`renameProfile(name, newName)`
- `name` Name of the profile to rename
- `newName` Name to change to

Renames the profile with the given name to the new name. Will not change the name if the new name is already taken.

Returns true or false on success.

`moveProfile(name, direction)`
- `name` Name of profile to be moved
- `direction` Direction to move the profile, a string either 'up' or 'down'

Changes the index of the profile with the given name in the profiles array, either up or down.

Returns true or false on success.

`toggleModInProfile(profileName, modName)`
- `profileName` Profile to toggle the mod in
- `modName` Name of the mod to toggle

Sets the mod in the given profile to be activated or deactivated, depending on its current status.

Returns true or false on success.

`updateProfiles()`

Checks through all the profiles, using the internal variable `modNames`. Removes mods from the profiles that are no longer in modNames, or adds mods to the profiles that weren't there (setting them deactivated).

Returns true or false on error.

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