This is the design document for the project. A reminder to myself, this isn't what the app _is_, it's what it _should be_.  
I have very little design experience, so expect this to be rough and prone to changes. It will hopefully serve as an improvement over the haphazard and overeager programming mindset that has served as the basis of the application so far.  
So let's make the app well-thought out!

##### Table of Contents:
[Directory Structure](#directory-structure)  
[Configuration Data](#configuration-data)  
[Node Modules](#node-modules)  
[Module - App Manager](#app-manager)  
[Module - Profile Manager](#profile-manager)  
[Module - Mod Manager](#mod-manager)  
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

Saves application configuration, returns true or false on success

`buildAppConfig(appDataPath, electronDialog, screenWidth, screenHeight)`
- `appDataPath` Location of user's application data directory
- `electronDialog` Instance of Electron's dialog object
- `screenWidth` Screen width of user's monitor
- `screenHeight` Screen height of user's monitor

Creates all of the configuration variables needed by the application. Attempts to automatically find necessary file paths, but uses electron dialog to get the paths from user if it can't find them.

#### Profile Manager:

#### Mod Manager:

## Custom Events
Events will be planned out more thoroughly later. We've been using the ipc modules in a most unwieldy way

## User Stories
- [ ] I should be able to view my installed mods  
- [ ] I should be able to browse and download mods on the online portal  
- [ ] I should get notified when one of my installed mods has an update available, and have the option of letting the app update them automatically  
- [ ] I should be notified if a mod is missing a required dependency  
- [ ] I should be able to download all dependencies for a mod  
- [ ] I should be able to set which mods are enabled as a profile and easily swap between profiles