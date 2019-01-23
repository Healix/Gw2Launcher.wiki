## Adding an account
Click the add account button to create your first account. To create future accounts, either right click one of the buttons to bring up the menu, or hold ALT to show the add account button.

## Account Settings
Settings that are specific to an account can be accessed by right clicking the account and selecting Edit.

#### General
###### Identifier / account or display name
Enter anything you want to identify this account. It's only used for display purposes.

#### Local.dat
Specify the Local.dat file you want to use for the account. If nothing is set, it will default to the one normally used by Guild Wars 2. For your first account, feel free to use the default, but for each additional account, you will want to either copy an existing file or create a new one. I recommend starting with a new one, as Local.dat can bloat with every patch - a clean file is around 20 MB.

Note that Local.dat is where your email/password is stored, as well as other hardware-related settings and a total list of all files.

#### Local.dat / Graphics
Specify the GFXSettings.xml file you want to use for the account. If nothing is set, it will default to the one normally used by Guild Wars 2.

## Settings
Settings for Gw2Launcher and settings that affect all accounts can be accessed by right clicking any account and selecting Settings.

#### Automatically login to character select
As of January 22, 2019, the -email and -password options have been disabled, meaning it's no longer possible to skip the launcher and go directly to character select.

For the alternative, enable the "automatically login on the launcher" option, and on the launcher, check the auto-play box. This will effectively automatically login on the launcher once it loads, then go to character select after a 5s delay.

## Launching

Click the account's button to launch the account. If you have not yet set the path to GW2, you will be prompted to do so now. To change the settings, right click an account button or the tray icon to bring up the menu.

On your first launch of each unique Local.dat file, you will be asked if you want to launch the game normally to modify your settings. This is required if you need to change the email/password remembered on the launcher, as well as a few other local settings. Note that Guild Wars 2 is in read-only mode when its sharing access to its files and thus cannot save any changes you make to its local settings. To launch an account normally in the future, right click it > Selected > Launch (normal). By default, accounts are started in shared mode, which allows multiple accounts to be opened simultaneously.

## Recommended tools
These tools can be found under the Tools menu by right clicking any account.
#### Asset server proxy
Each Local.dat file needs to be updated with every patch. By using the asset proxy, these files will be cached, preventing you from downloading the same ~30 MB update multiple times. Which asset servers you're downloading from will also be prioritized based on their performance.

#### Delete cache folders
GW2 will create a gw2cache folder in %temp% every time its web browser is initialized, which can happen multiple times per launch. This can quickly add up to a lot of wasted space. Enabling this tool will automatically delete any unused caches when launching the game.

#### Screenshots
Tired of the 999 limit, low quality JPEGs or uncompressed bitmaps? The screenshots tool can be found under Settings > Tools, and be used to rename screenshots and/or convert them as they're taken from BMPs to either higher (or even lower) quality JPEGs or lossless PNGs.