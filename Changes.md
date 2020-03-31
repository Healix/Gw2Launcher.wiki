### March 31, 2020, Build 4842 | release 12

##### Fixes
- Fixed a bug preventing old temporary files from being deleted


***


### November 2, 2019, Build 4841 | release 11

##### Settings
- Added an option to darken the white window GW2 initially creates when starting the game, found under Settings > General > Windows

##### Backups
- Additional backups will now be created periodically when something has changed
- Restoration will happen automatically if needed
- Backups can be found under %appdata%/Gw2Launcher/backups

***


### August 24, 2019, Build 4805 | release 10

##### Fixes
- Updated network authorization to support site changes


***


### May 26, 2019, Build 4785 | release 9

##### Settings
- A button to immediately close all accounts can be enabled under Settings > Style

  ##### Launching (General)
  - A new option has been added to prevent GW2 from launching CoherentUI from its own bin folder. Either this option, or "localized account execution" should be enabled to prevent CoherentUI from crashing when rapidly launching multiple accounts

    ##### Localized accounts execution
    - All folders under GW2's folder will now be included to help with addons that require additional files
    - An additional option has been added to not include addons (unknowns) under GW2's folder

  ##### Tools
  - A new section for Local.dat has been added
    ##### Local.dat
    - Gw2Launcher is now capable of directly modifying Local.dat
    - The time it takes to update multiple Local.dat files can now be greatly reduced by allowing Gw2Launcher to copy the patch between all the files, rather than GW2 patching each one individually
    - The location of the gw2cache folder can now be saved (applies after updating), which should improve the loading time of the game, and primarily the BLTC 

##### Dailies
- Expansion requirements are now shown

##### Fixes
- The "bring to front" option will no longer apply while updating
- The account bar will no longer be shown after closing the settings when it was previously hidden
- Local.dat files will now be verified after updating to help with manual modifications
- Fixed a crash caused by custom window messages on 64-bit
- Any usage of -shareArchive will now be dropped from the command line when selecting to launch normally


***


### March 8, 2019, Build 4674 | release 8

##### Fixes
- Fixed a display error when the dailies window was left-aligned
- Fixed a bug where instances of Gw2Launcher would remain open when launching accounts using a shortcut with additional parameters
- Fixed an error where GW2 could load with default graphics settings when sharing a GFXSettings.xml file
- Improved scaling

##### Command line
- Specific Local.dat files can be updated using the option "-update [path1] [...]" where paths can be a file, directory or include wildcards such as "C:\\\*\\\*.dat"


***


### March 4, 2019, Build 4582 | release 7

##### Fixes
- YoloMouse will now work with accounts using custom paths
- The changelog will no longer show changes from older builds
- The changelog will no longer be shown twice when updating


***


### February 24, 2019, Build 4579 | release 6

##### UI
- The icon for Gw2Launcher has been changed to prevent confusing it and GW2
- It is now easier to click outside of the account area to clear your selection
- Accounts can now be sorted in a custom order - when enabled, drag accounts to move them
- The account and settings window can now be resized vertically and will have it saved

##### Settings
- The action when clicking an inactive account can now be configured to either launch it, or launch it normally (one account at a time)
- Added an option to highlight the last active account that had its window focused
- Added an option to change the icon displayed by the client window to the account's icon
- A warning will now be displayed when selecting Gw2.exe from Program Files, which will also offer to fix it by giving permission to the Guild Wars 2 folder
- With the new Gw2Launcher icon, you can now select to use the default Guild Wars 2 icon when creating shortcuts
Launching
- The number of simultaneous active accounts can now be limited
- A delay can now be set when launching multiple accounts, either by a specific amount of seconds, or until the previous account has loaded the game (character select)
- Accounts can now be launched using their own executable path, which will reduce load times by preventing CoherentUI from being copied on every launch and allow for individual accounts to use custom DLLs

##### Accounts
- A color and icon can now be assigned to an account, which are primarily used by the account bar
- A dialog will now be shown to help with choosing a Local.dat and/or GFXSettings.xml file when one hasn't been selected
  ##### Automatically login to character select
  - With the ability to bypass the launcher disabled, this option has been changed and can be used by accounts with or without their credentials remembered
  - Stored credentials can now be automatically entered into the launcher
  - The launcher can now "play" immediately after logging in
  ##### Windowed mode
  - You can now select to have the bounds saved by moving or resizing the window itself
  - You can now select to prevent changes to the window, where any attempt to move or resize it will be blocked
  - The window can now be shown on top of other windows

##### Account bar
- The account bar displays accounts in a taskbar or list format and can be enabled under the tools section of the settings
- The top/left of the bar can be dragged to move it, while the bottom/right can be used to resize it
- Settings for the bar can be accessed by right-clicking the top/left of the bar or any empty area
- By default, the bar is set to a vertical list format as an overlay and will show all accounts ordered by when they were started and grouped by whether they're active or not

##### Fixes
- Accounts will now be assigned their own temporary folders to prevent overlapping  the cache folders used by CoherentUI
- Fixed a Windows lock when dragging a shortcut and opening the start menu, then dropping it on Gw2Launcher
- Fixed a crash caused by an unexpected amount of low level dailies


***


### December 24, Build 4130 | release 5

##### UI 
- By default, clicking an active account will now focus its window, and holding left click will terminate it. These actions can be configured under Settings > Style >  Actions
- Multiple accounts can now be selected by right-click dragging, which will show the selection menu upon release
- Sorting accounts by name is now alphanumeric instead of alphabetic
- A list of changes will now be shown when a new version of Gw2Launcher is available

##### Options
- Added an option to show Gw2Launcher on top of other windows
- Added the ability to change where screenshots are saved
- Added an option to show the progress when background downloading patches
- Added most of GW2's command line options to the UI, with the exception of those that would break compatibility
- A virtual path can now be configured to change the path shown by the game, which is mainly seen when taking screenshots
  ##### Advanced
  - The process priority and processor affinity of launched accounts can now be configured
  - Added an option to prioritize CoherentUI, potentially improving the frame rate of the BLTC when under load

##### Tools
- A tools section has been added to the settings, which includes the pre-existing option to delete cache files
- Old crash logs can now be automatically deleted
- Screenshots can now be automatically renamed and *.bmp screenshots can be automatically converted to either a JPG with a specified quality or a lossless PNG
- Notes can now be added to accounts, which can be set to expire after a time and show a notification upon expiry
- Daily achievements can now be shown, which by default is snapped to the main window, but can be dragged away to become independent

##### Accounts
- GFXSettings.xml can now be configured per account and its settings can be modified outside of the game
- An API key can now be added, which is currently used for daily information
- The daily login indicator is now shown as a daily login chest and another indicator for dailies has been added
- Added an API option to track daily completion if the account hasn't reached the 15k point limit (tracking the actual daily is not currently supported by the API)
  ##### Windowed mode positioning
  - Snapping to a 10px grid, the edges of the screen and other accounts can now be toggled
  - Added a tool to automatically resize windows to fill the screen

##### Network authorization
- Network authorization can now be configured per account and enabled under the settings. This feature will automatically login to the account to trigger the network authorization if needed, allowing you to enter the code
- If an authenticator is used, its key can be added to the account to allow the code to be automatically entered
- Manually flagging accounts to authenticate on their next launch can be done by right clicking an account > Tools > Network Authorization
