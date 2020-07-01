# OMI proves everything can be done in plain DCL!

![OMI Logo](https://oveas.net/oveas/omilogo.png)

OMI is a DCL application which can be used to create menu structures and handle all I/O for all kind of interactive procedures.
Even though OMI is written completely in DCL, it is a full programming environment, with client/server support (unattended modules using mailboxes to communicate), a full-blown calculator with floating point support, string encryption and more!

OMI reads menu files (file_name.MNU), and builds a window on character cell terminals (VTxxx) in which the user can enter inputs, jump to sub-menus, and call OMI modules to perform predefined tasks, but using menu options and internal commands. 

## Overview

OMI is not an application to perform different functions. It's a menu interpreter, and all actual tasks have to be written as OMI modules (file_name.OMI), using DCL commands. To make writing of these modules easier, several OMI commands are available to the modules.
Since version 2.0, modules can run unattended in the background, using full OMI functionality. Mailboxes can be used to communicate with interactive OMI sessions, thus creating a complete environment with system-wide capabilities.
More information about this can be found in the topic Calling_Modules in the online help, and in the documentation.

Also, menu files have to be written. The topic Menu_File of the online help describes the several sections of menu files. The distribution of OMI also includes an example menu (OMI$EXAMPLE.MNU) with one module (OMI$EXAMPLE.OMI) to show some of the possibilities. 

## Features

* Looks and feels like any VMS application,
* No binary code, everything is plain DCL,
* Built in calculator with floating point support,
* Built in menu file syntax validator,
* Support for unattended background processes,
* Menus can be protected with several security levels,
* Different levels of a menu can have different owners,
* Password protection,
* Menu files can have encrypted items using multiple keys,
* Support for on-the-fly menus,
* Privileged users can modify menus without leaving OMI,
* Full access to DCL commands,
* Configuration of the layout and the behavior is user specific,
* Several OMI commands for use in menu files and on the OMI prompt,
* Use of DCL in OMI modules is very easy using the OMI ToolBox,
* ToolBox can be very easily extended with your own tools,
* Menu specific help can easily be added. 
