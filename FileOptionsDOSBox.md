# Program options dialog page "DOSBox"

On this page you can configurate the DOSBox versions to use with DFendX.

- **DOSBox installation**<br>
DFendX can manage multiple DOSBox installations. From this dropdown box you can choose which installation you want to configurare. You can add and delete as many installations as you want to, but on installation - called "Default" - is marked as undeleteable. You can choose for each profile from the [profile editor](ProfileEdit) which DOSBox installation to use.<br>
(Default value for this option: "Default")
- **DOSBox folder**<br>
In this edit field you can enter the path of the DOSBox installation you want to use.<br>
In portable mode this directory is stored relatively to the program folder **at program end**. When DFendX is started again it **will make absolute paths for the three directories again**. So this directory is shown here with absolute paths in any operation mode.

## "More settings for this DOSBox installation" dialog

This button will only be visible if the advanced setup mode is selected at the bottom of the program options dialog.

- **DOSBox folder**<br>
(The path in this edit field is the same as in the main program options window.) In this edit field you can enter the path of the DOSBox installation you want to use.<br>
In portable mode this directory is stored relatively to the program folder **at program end**. When DFendX is started again it **will make absolute paths for the three directories again**. So this directory is shown here with absolute paths in any operation mode.
- **DOSBox language file**<br>
In this box you can select the language that should be used inside DOSBox for messages. DFendX will list all available `*.lng` files from your DOSBox directory. To add a new (downloaded) DOSBox language just copy the `*.lng` file to your DOSBox directory and reopen the program options dialog.
- **Keyboard layout**<br>
From this dropdown box you can select the keyboard layout you want to use in DOSBox. If you choose "default", the default keyboard layout from your language file will be used. (Or the keyboard layout from the started profile if you have selected a custom keyboard layout in the profile.)
- **Codepage**<br>
From this dropdown box you can select the codepage you want to use in DOSBox. If you choose "default", the codepage layout from your language file will be used. (Or the codepage from the started profile if you have selected a custom codepage in the profile.)
- **Keymapper config file**<br>
In the keymapper configuration file changes to the default keyboard setup made via the [DOSBox keymapper](RunDOSBoxKeymapper) are stored. The path to the keymapper file can be absolute or relative to the [base directory](FileOptionsDirectories).<br>
(Default value for this option: ".\mapper.txt")
- **Additional command line parameters when calling DOSBox**<br>
In this edit field you can specify additional command line parameters which will be used when starting DOSBox.<br>
(Default value for this option: none)
- **Hide DOSBox console**<br>
The DOSBox console will show additional status and error messages while DOSBox is running. When running a normal game the colsole is not needed and can be hidden by activating this checkbox.<br>
(Default value for this option: on)
- **Center DOSBox window**<br>
If this option is turned on, the DOSBox window will be centered on the desktop if starting an non-fullscreen profile.<br>
(Default value for this option: off)
- **Disable screensaver when DOSBox is running**<br>
By activating the option you can avoid the starting of the Windows screensaver while DOSBox is running even if you do no enter anything via mouse or keyboard.<br>
(Default value for this option: off)
- **Wait before closing the console if DOSBox has an error**<br>
If this option is activated, the DOSBox console will not automatically close on DOSBox close if an error occured while DOSBox was running.<br>
(Default value for this option: on)
- **SDL videodriver**<br>
In this dropdown box you can select the videodriver SDL should use. SDL is the system-backend of DOSBox.<br>
(Default value for this option: "DirectX")
- **Enable HTTP Internals API**<br>
Turns on the HTTP REST API for this installation. When enabled, it listens on `http://127.0.0.1:8086` and can read and write guest RAM, CPU registers and DOS internals.<br>
(Default value for this option: off)
- **Enable Monitor Port**<br>
Opens a localhost console that can reconfigure the running machine. When enabled, it listens on port 4444.<br>
(Default value for this option: off)
- **Custom settings**<br>
The lines entered in this edit field are added to the DOSBox configuration file when running DOSBox. You can overwrite all other settings by writing something in this box. Also settings perhaps offered by some newer DOSBox versions can be used by writing the configuration lines to this field.

**See also:**

[Program options dialog](FileOptions)<br>
[Global DOSBox settings](FileOptionsDOSBoxGeneral)
