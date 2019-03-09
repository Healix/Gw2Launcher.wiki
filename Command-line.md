### Normal usage

These options may be used in any order

#### -l:silent

Instructs Gw2Launcher to start minimized or hidden in the tray if enabled. This is included in shortcuts by default.

#### -l:uid:#

Instructs Gw2Launcher to launch the account with the specified ID #, which can be found under the account's statistics. This option can be included multiple times to launch multiple accounts.

**Note**: Any options other than the "-l:" options will be passed on to GW2

***

### Strict usage

These options must occur first in the command line and in the specified order

#### -update "path1" "path2" "etc"

Updates the specified Local.dat files using Gw2Launcher. Paths can be a file, directory or include wildcards.

To include all dat files in a folder:  
-update "c:\\example\\\*.dat"

To include all dat files in a folder and all of its sub folders:  
-update "c:\\example\\\*\\*.dat"

#### -pu -handle -pid 0 "AN-Mutex-Window-Guild Wars 2" 0

Kills GW2's mutex if available, then exits.