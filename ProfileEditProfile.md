# Profile editor dialog page "Profile"

On this page you can configurate the main settings for your profiles. The content of this pages differs depending of the profile type (DOSBox profile, ScummVM profile or Windows game profile).

- **Select icon**<br>
You can define an icon for each profile. The icon will be shown in the games list in most [view modes](ViewModes). The icons can be managed global via the [icon manager](ExtrasManageIcons) but you can also choose any icon file for use with the profile. If you use a custom icon file, you can use relative path names like for all other game data.
- **Delete icon**<br>
The delete icon button will remove the selected icon from the profile data record. The icon file itself will not be deleted when removing the icon from the profile.
- **Profile name**<br>
The name entered in this field will be shown in the games list. The name will not directly be used for the file name (like D-Fend v2 did) so you can enter any characters in this field.
- **Filename**<br>
In this field you can edit the filename (without extension) which will be used when storing the profile. All non valid characters for filenames will be removed automatically. When adding a new profile the filename field will be disabeled because the first filename will be generated from the initial profile name.
- **Program** (only availalbe in DOSBox and Windows mode)<br>
In this box you can define the program file to run and the parameters to use. The file name will be stored relatively to the base folder (defined on the [directories](FileOptionsDirectories) page of the [program options](FileOptions) dialog). DFendX will translate it to the DOSBox directory structure at run time. If the current profile is a DOSBox based profile, you can also select **File path is relaive to the DOSBox directory structure**. In this case DFendX will treat the path as a DOSBox pathname and will not try to translate it in anyway when running the program file.
- **Setup** (only availalbe in DOSBox and Windows mode)<br>
In this box you can define the setup file to run and the parameters to use. The usage of a setup file is optional. The file name will be stored relatively to the base folder (defined on the [directories](FileOptionsDirectories) page of the [program options](FileOptions) dialog). DFendX will translate it to the DOSBox directory structure at run time. If the current profile is a DOSBox based profile, you can also select **File path is relaive to the DOSBox directory structure**. In this case DFendX will treat the path as a DOSBox pathname and will not try to translate it in anyway when running the setup file.
- **Extra program files** (only availalbe in DOSBox and Windows mode)<br>
Additionally to the program and the setup file you can define more files to be associated with the profile via this extra program files button. The files defined in this dialog will be offered to run via the context menu of the profile.
- **No Windows file warnings for this profile** (only availalbe in DOSBox mode)<br>
DFendX will warn you, if you try to execute a Windows EXE file in DOSBox because DOSBox is not able to execute Windows program files. But there are a few games containing DOS and Windows code in a single EXE file. When using such an EXE file DFendX would warn you because it detects the Windows part of the file. To deactivate this (in this case useless) warnings you can activate this option. (The checkbox will appear only if a Windows EXE file is selected as game or setup file.)
- **Game** (only available in ScummVM mode)<br>
From this box you can choose the name of the game you want to run. (ScummVM needs to know which of the supported games you want to run because it applys different settings to the different games.)
- **Game folder** (only available in ScummVM mode)<br>
In this box you can select folder where ScummVM should look for the game files and the name of the game to run.
- **Extract game files from this zip file to the folder** (only available in ScummVM mode)<br>
If this option is checked (and there is a zip file entered in the edit field below) DFendX will extract the given zip file to the folder selected in the "Game folder" before running ScummVM. ScummVM itself will be executed the normal way with the given game folder. When ScummVM quite DFendX will repack the content of the game folder to the archive file and then delete the games folder.

**See also:**

[Profile editor dialog](ProfileEdit)
