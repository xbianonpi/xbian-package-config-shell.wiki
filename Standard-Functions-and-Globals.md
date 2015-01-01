#Standard Functions<br />
Here is a list of standard functions and globals meant to make the developing xbian-config-shell modules much easier and uniform.<br />
<br />
__BACKTITLE__ [XBian + current version e.g. XBian 1.0a5]<br />
__ASKFORREBOOT__ [Does the user need to reboot for the changes to take effect]<br />
__LOCALPKGDBUPDATED__ [Make sure the apt database is only updated once per xbian-config session]<br />
__REMOTEPKGDBUPDATED__ [Make sure the apt database is only updated once per xbian-config session]<br />
__APTUPDATELISTUPDATED__ [Make sure the apt database is only updated once per xbian-config session]<br />
__ORIGINALIFS__ [Store the default bash word delimiter]<br />
__APTBASE__ [The main apt mirror url]<br />
__BASEBATH__ [The root of xbian-config]<br />
__LANGUAGE__ [The default language of xbian-config]<br />
##array
###searchArrayFn()
Searches an array for a value and returns its index<br />
<br />
__Arguments__<br />
_mixed_ [value to search for]<br />
_@_ [array of values to search in]<br />
<br />
__Returns__<br />
_integer_ [index of the found value or 99 if nothing has been found]<br />
<br />
__Example__
```
ARRAY=(1 2 3 4 5)
searchArrayFn "2" "${ARRAY[@]}"
echo $?
1
```
##config
###updateConfigVarFn()
Update a Raspberry Pi /boot/config.txt setting<br />
<br />
__Arguments__<br />
_string_ [key of the value]<br />
_mixed_ [value of the value]<br />
<br />
__Example__<br />
```
grep sdtv_mode /boot/config.txt
sdtv_mode=2
updateConfigVarFn sdtv_mode 1
grep sdtv_mode /boot/config.txt
sdtv_mode=1
```
###selectConfigVarFn()
Returns a Raspberry Pi /boot/config.txt setting<br />
<br />
__Arguments__<br />
_string_ [key to select value from]<br />
<br />
__Returns__<br />
_mixed_ RETURN [found value of empty when nothing has been found]<br />
<br />
__Example__<br />
```
grep sdtv_mode /boot/config.txt
sdtv_mode=2
selectConfigVarFn sdtv_mode
echo $RETURN
2
```
###deleteConfigVarFn()
Removes a Raspberry Pi /boot/config.txt value<br />
<br />
__Arguments__<br />
_string_ [key to delete from config]<br />
<br />
__Example__<br />
<br />
```
grep sdtv_mode /boot/config.txt
sdtv_mode=2
deleteConfigVarFn sdtv_mode
grep sdtv_mode /boot/config.txt
```
##dialogs
###Global Variables
__DEFAULTWIDTH__ The default width of a dialog<br />
__DEFAULTHEIGHT__ The default height of a dialog<br />
__DEFAULTCOPSEP__ The default character used as the column separator<br />
__DEFAULTDELIMITER__ The default character that replaces the space character<br />
<br />
###showMsgDlg()
This dialog waits for user input until it closes<br />
<br />
__Arguments__<br />
_mixed_ [main text of the dialog]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the ok label]<br />
<br />
__Example__<br />
```
showMsgDlg "Hello World" 
```
![showMsgDlg](http://www.xbian.org/api/showMsgDlg.jpg)
###showInfoDlg()
This dialog closes when another dialog is loaded instead<br />
<br />
__Arguments__<br />
_mixed_ [main text of the dialog]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
<br />
__Example__<br />
```
showInfoDlg "Hello World" 
```
![showInfoDlg](http://www.xbian.org/api/showInfoDlg.jpg)
###showTextDlg()
This dialog shows the content of a file<br />
<br />
__Arguments__<br />
_string_ [location of the file being showed]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the ok label]<br />
<br />
__Example__<br />
```
showInfoDlg "/boot/config.txt" 
```
![showTextDlg](http://www.xbian.org/api/showTextDlg.jpg)
###showConfirmDlg()
This dialog asks the user to choose between two options<br />
<br />
__Arguments__<br />
_mixed_ [main text of the dialog]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the yes label]<br />
_string_ [(optional) text of the no label]<br />
<br />
__Returns__<br />
_integer_ ? [0: yes, 1: no]<br />
<br />
__Example__<br />
```
showConfirmDlg "Hello World" $DEFAULTHEIGHT $DEFAULTWIDTH "Hello" "Bye"
echo $?;
0
```
![showConfirmDlg](http://www.xbian.org/api/showConfirmDlg.jpg)
###showMenuDlg()
This dialog shows a vertical menu with various numbers of columns<br />
<br />
__Arguments__<br />
_mixed_ [descriptive text of the dialog which shows above the menu]<br />
_string_ [menu items]<br />
_integer_ [(optional) the number of menu items]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the select label]<br />
_string_ [(optional) text of the return label]<br />
<br />
__Returns__<br />
_integer_ ? [0: select, 1: return]<br />
_integer_ RETURN [selected menu item]<br />
<br />
__Example__<br />
```
showMenuDlg "An example menu" "1%Item!-!\\"Description\\"%2%Item!-!\\"Description\\""
echo $?;
0
echo $RETURN;
1
```
![showMenuDlg](http://www.xbian.org/api/showMenuDlg.jpg)
###showRadioDlg()
This dialog shows a vertical radio list with various numbers of columns. The main difference from the menu dialog is that the radio dialog can have a pre-selected menu item<br />
<br />
__Arguments__<br />
_mixed_ [descriptive text of the dialog which shows above the menu]<br />
_string_ [menu items]<br />
_integer_ [(optional) the number of menu items]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the select label]<br />
_string_ [(optional) text of the return label]<br />
<br />
__Returns__<br />
_integer_ ? [0: select, 1: return]<br />
_integer_ RETURN [selected menu item]<br />
<br />
__Example__<br />
```
showRadioDlg "An example radio" "1%Item!-!\\"Description\\"%off%2%Item!-!\\"Description\\"%on"
echo $?;
0
echo $RETURN;
2
```
![showRadioDlg](http://www.xbian.org/api/showRadioDlg.jpg)
###showChecklistDlg()
This dialog shows a vertical checklist with various numbers of columns. The main difference from the radio dialog is that the users can select multiple items items<br />
<br />
__Arguments__<br />
_mixed_ [descriptive text of the dialog which shows above the menu]<br />
_string_ [menu items]<br />
_integer_ [(optional) the number of menu items]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the select label]<br />
_string_ [(optional) text of the return label]<br />
_string_ [(optional) add an optional button]<br />
<br />
__Returns__<br />
_integer_ ? [0: select, 1: return]<br />
_integer_ RETURN [selected menu items in a newline separated list]<br />
<br />
__Example__<br />
```
showChecklistDlg "An example radio" "1%Item!-!\\"Description\\"%on%2%Item!-!\\"Description\\"%on"
echo $?;
0
echo -e "$RETURN";
1
2
```
![showCheckDlg](http://www.xbian.org/api/showCheckDlg.jpg)
###showInputDlg()
This dialog give the ability for user input<br />
<br />
__Arguments__<br />
_mixed_ [descriptive text of the dialog which shows above the menu]<br />
_string_ [the value of the textbox]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the change label]<br />
_string_ [(optional) text of the cancel label]<br />
<br />
__Returns__<br />
_integer_ ? [0: change, 1: cancel]<br />
_mixed_ RETURN [inputted text]<br />
<br />
__Example__<br />
```
showInputDlg "Hello" "World"
echo $?;
0
echo $RETURN;
World
```
![showInputDlg](http://www.xbian.org/api/showInputDlg.jpg)
###showPassDlg()
The same as the input dialog except that every character is replaced by an asterix<br />
<br />
__Arguments__<br />
_mixed_ [descriptive text of the dialog which shows above the menu]<br />
_string_ [the value of the textbox]<br />
_integer_ [(optional) height of the dialog]<br />
_integer_ [(optional) width of the dialog]<br />
_string_ [(optional) text of the change label]<br />
_string_ [(optional) text of the cancel label]<br />
<br />
__Returns__<br />
_integer_ ? [0: change, 1: cancel]<br />
_mixed_ VALUES [inputted text]<br />
<br />
__Example__<br />
```
showPassDlg "Hello World"
echo $?;
0
echo -e "$VALUES";
World
World
```
![showPassDlg](http://www.xbian.org/api/showPassDlg.jpg)
###showErrorDlg()
Show the standard system error dialog<br />
<br />
__Example__<br />
```
showErrorDlg
```
![showErrorDlg](http://www.xbian.org/api/showErrorDlg.jpg)
###showLoadingDlg()
Show the standard system loading dialog<br />
<br />
__Example__<br />
```
showLoadingDlg
```
![showLoadingDlg](http://www.xbian.org/api/showLoadingDlg.jpg)
##Language
###Global Variables
__LANGARRAY__ An array of the (English) name of a language as the key and the abbreviation as the value<br />
_..... Name of the language as the variable definition with the name of the language as it is called in the language itself as the value e.g. _ENGLISH="English" or _DUTCH="Nederlands"<br />
<br />
###getLanguageFn()
__Returns__<br />
_string_ [abbreviation of the selected language]<br />
<br />
__Example__<br />
```
getLanguageFn
echo $LANGUAGE
en
```
##markup
###Global Variables
__TBLCOLUMNCENTER__ Do the values of the columns of this dialog need to be centered of left aligned. 1: centered, 0: left-aligned<br />
###wrapTxtFn()
Wraps the text inside a predefined width<br />
<br />
__Arguments__<br />
_string_ [Text that needs to be word wrapped]<br />
_integer_ [(optional) The width of the dialog]<br />
<br />
__Returns__<br />
_string_ WRAPPEDTXT [Word wrapped text]<br />
_integer_ HEIGHT [The height of the wrapped text]<br />
<br />
###centerTxtFn()
Centers the text inside a predefined width<br />
<br />
__Arguments__<br />
_string_ [Text that needs to be centered]<br />
_integer_ [(optional) The width of the dialog]<br />
<br />
__Returns__<br />
_string_ CENTEREDTXT [Centered text]<br />
<br />
###valignTxtFn()
Centers the text inside a predefined width<br />
<br />
__Arguments__<br />
_string_ [Text that needs to be centered]<br />
_integer_ [(optional) The height of the dialog]<br />
<br />
__Returns__<br />
_string_ CENTEREDTXT [Centered text]<br />
<br />
__Global Example__<br />
```
wrapTxtFn "Hello World, Hello World, Hello World, Hello World, Hello World, Hello World" $(($DEFAULTWIDTH-4))
centerTxtFn "$WRAPPEDTXT" $(($DEFAULTWIDTH-4));
valignTxtFn "$CENTEREDTXT" $(($DEFAULTHEIGHT+4)) $DEFAULTWIDTH;
showMsgDlg "$ALIGNEDTXT" $(($DEFAULTHEIGHT+1)) $DEFAULTWIDTH;
```
![showMsgDialogMarkup](http://www.xbian.org/api/showMsgDialogMarkup.jpg)
###trimLnFn()
Trims the leading and trailing white spaces<br />
<br />
__Arguments__<br />
_string_ [Text that needs to be trimmed]<br />
<br />
__Returns__<br />
_string_ TRIMMEDLN [Trimmed text]<br />
<br />
__Example__<br />
```
TEXT="  Hello World  "
echo $TEXT
  Hello World
trimLnFn $TEXT
echo $TRIMMEDLN
Hello World
```
###createTableFn()
Create a table with columns and rows that can be directly used in the menu, radio or checklist dialog.<br />
<br />
__Arguments__<br />
_string_ [Are you creating a table for a radio (or checklist) dialog or for a menu dialog]
_array_ [An array of all the rows of the table. Every value represents a column. All rows need to have the same number of values]
_array_ [An array of values of the header of the table. Every value represents a column. The number of values must match the number of values of the rows]
<br />
__Returns__<br />
_string_ HEADER [A preformatted string that can be used as the descriptive text in a menu, radio or checklist dialog]<br />
_string_ MENU [A preformatted string that can be used for create the rows in a menu, radio or checklist dialog]<br />
_integer_ ROWS [The number of rows of the menu]<br />
<br />
__Example__<br />
```
MENU=();
MENU+=(1",\ZnItem");
MENU+=(2",\ZnItem");
createTableFn "menu" "#,\ZbName" "${MENU[@]}"
centerTxtFn "$HEADER" $(($DEFAULTWIDTH+12));
showMenuDlg "$CENTEREDTXT" "$ROWS" ${#MENU[@]} $((${#MENU[@]}+8))
```
![showTableMarkup](http://www.xbian.org/api/showTableMarkup.jpg)
##packages
###localPackageDBOutdatedFn()
Updates the list of available apt mirrors. This list is stored the _aptmirror_ file in the config folder of xbian-config<br />
<br />
__Returns__<br />
_integer_ ? [1: outdated, 0: up-to-date]<br />
<br />
__Example__<br />
```
localPackageDBOutdatedFn
echo $?
1
```
###updateAptMirrors()
Checks if the local apt-cache database is outdated or not<br />
<br />
__Returns__<br />
_integer_ ? [1: yes, 0: no]<br />
<br />
__Example__<br />
```
updateAptMirrors
echo $?
1
```
###downloadPackageListFn()
Downloads the package list from (one of) our apt mirror. This list is stored the _pkglist_ file in the config folder of xbian-config<br />
<br />
__Returns__<br />
_integer_ ? [1: succeeded, 0: failed]<br />
<br />
__Example__<br />
```
downloadPackageListFn
echo $?
1
```
###getPackageVersionFn()
Get the locally installed version of a package<br />
<br />
__Arguments__<br />
_string_ [Package name]<br />
<br />
__Returns__<br />
_integer_ [Version of the installed package]<br />
<br />
__Example__<br />
```
echo $(getPackageVersionFn wget);
1.13.4-3
```
###updateAptFn()
Update the local apt database<br />
<br />
__Returns__<br />
_integer_ ? [1: succeeded, 0: failed]<br />
<br />
__Example__<br />
```
updateAptFn
echo $?
1
```
###(deprecated) getAllPackagesForInstallFn()
Get a list of all packages that can be installed from our apt repository<br />
<br />
__Returns__<br />
_string_ [List of available packages]<br />
<br />
###(deprecated) getAptErrorCodeFn()
Parses the error codes returned by an apt command<br />
<br />
__Returns__<br />
_integer_ [1: already newest version, 2: package not found, 3: unable to locate package, 4: downgrading package, 5: size mismatch, 6: internal package error/impossible situation, 0: Success]<br />
<br />
##system
###clrMemCacheFn()
Clears the system cache from the memory<br />
###clrFSCacheFn()
Clears any local cache created on the filesystem by xbian-config<br />
###asForRebootFn()
Sets the internal global variable ASKFORREBOOT to 1 and also set this flag inside the /tmp/xbian-config-reboot file for additional usage in the CLI<br />