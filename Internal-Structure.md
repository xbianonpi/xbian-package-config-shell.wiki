###Introduction<br />
<br />
xbian-config is a fully modular wrapper written in Bash. It has extended the basic `dialog` functionality with some feature to easily create new modules.<br />
###Structure<br />
The basic structure of xbian-config consists of several folders and files.<br />
<br />
**config**<br />
This folder is meant to store files that can be used as a permanent storage of settings.<br />
<br />
**functions**<br />
This folder consists of several functions that are used across multiple modules or that are used in the core of xbian-config. These functions can be seen as the `classes` that you would come across in other languages.<br />
<br />
**lang**<br />
The root language folder consists of general language variables that are used in the core of xbian-config.<br /><br />
**modules**<br />
This folder contains the different modules.<br />
<br />
__prereqs__<br />
This goal of this file is to check if a prerequisites are met for using xbian-config. If your modules requires an additional package, you can expand the list on line 25.<br />
<br />
__struct__<br />
This file contains the basic structure of xbian-config and all it's (sub)menu's. The (sub)menu's are created from the tree as found in this file. Each menu item contains a number and the name of the module.<br />
###Two functions<br />
xbian-config provides two different ways of configuring the system. The first one is through the `dialog` created gui. The other one are just plain commands through the command line interface. If no arguments are given to xbian-config, then the gui will be loaded. If arguments are given, the cli will be loaded.<br />
<br />
**GUI**<br />
The gui is meant to easily configure the system through SSH. It is also meant for users that don't run an additional gui like XBMC.<br />
<br />
**CLI**<br />
By enabling a command line control of xbian-config, the program has become the core in configuring the system. Additional other ports of xbian-config (such as through a website or as a plugin inside XBMC) can be easily created by controlling the existing modules through the CLI. By doing this, most bugs inside these ports (or xbian-config itself) can easily tackeled by fixing the core xbian-config. Also, the logic that is needed for most operations just has to be created once.<br />