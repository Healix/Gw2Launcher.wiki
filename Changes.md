### January 23
- The option to automatically login to character select has been disabled
- Accounts launched without a Local.dat or GFXSettings.xml file will now default to creating a new file if the one normally used by GW2 isn't already linked to an account (previously the default file would be used)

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
  - Added an option to prioritze CoherentUI, potentially improving the frame rate of the BLTC when under load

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
