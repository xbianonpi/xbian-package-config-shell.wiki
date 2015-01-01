Error codes across all arguments:

-  1: Success
-  0: Failed
- -1: Wrong number of arguments
- -2: Package not found
- -3: You need to run an updatedb first

### Empty
```
xbian@xbian:~/# xbian-config updates
Available arguments for module 'updates' are:
list progress updatedb install installtest
```
### [list]
Shows a list of all packages that can be updated
```
xbian@root:~# xbian-config updates list packages
1;xbian-package-webserver;1.0;1.1
2;xbian-package-config;1.3;1.4
```
Shows a list of all packages that can be updated
```
xbian@root:~# xbian-config updates list upgrades
1;xbian-update;1.0-0.4;1.0-0.5
```
1: Index of the package<br />
2: Full name of the package<br />
3: Installed version<br />
4: Available version<br />

### [progress]
Checks if apt is still running after an install or remove
```
root@xbian:~# xbian-config updates install packages 1
1
root@xbian:~# xbian-config updates progress
1
```
1: Apt is still running 0: Apt is not running

### [updatedb]
Updates the remove and local apt database.
```
root@xbian:~# xbian-config updates updatedb
1
```
1: All necessary updates could where run 0: Not already necessary updates could be done

### [install|installtest]
The installtest simulates an apt install to pre-check for any errors. The normal install directive actually installs the package. The last argument to be given is the number of the package that you could get from the `xbian-config updates list packages` or `xbian-config updates list updates`. That means a user can chose what packages he wants to update.
```
root@xbian:~# xbian-config updates install packages 1 5 10
1
```
The upgrade package is a special one. An XBian upgrade can currently only handle one step at a time. So, to go to XBian 1.0 Alpha 2 to XBian 1.0 Alpha 5, you first need to install 1.0 Alpha 3 and 1.0 Alpha 4 (in that order). The update will check if there are updates available and will update only to the first next version of the current version. So upgrading from XBian 1.0 Alpha 2 to XBian 1.0 Alpha 5 would take update 3 steps.
```
root@xbian:~# xbian-config updates install upgrades 1
1
```
1: Packages can be updated without problems<br />
2: These packages are already updated<br />
3: Packages not found in apt repository<br />
4: A newer version of these packages are already installed<br />
5: There is a size mismatch for the remote packages<br />
6: The packages itselves got a internal error<br />