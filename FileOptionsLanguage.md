# Program options dialog page "Language"

There three dropdown boxes on this page:

- **Program language**<br>
In this dropdown box you can select the language that will be used in the program for displaying the menus and dialogs. Changes in this box will take effect instantly without closing the dialog or restarting the program.<br>
To create your own language just click on "[Create new language](ExtrasLanguageEditor)" and enter the names for the shown identifiers in your language. You do not need any external program (even not a text editor) to create a DFendX language file.<br>
To add a new (downloaded) language file to you DFendX installation, copy the language file to the "`lang`" subfolder of the DFendX data folder (usualy "`C:\Users\YourName\DFendX`) and reopen the program options dialog. Now you should be able to select the new language from the dropdown box.
- **DOSBox language file**<br>
In this box you can select the language that should be used inside DOSBox for messages. DFendX will list all available `*.lng` files from your DOSBox directory. To add a new (downloaded) DOSBox language just copy the `*.lng` file to your DOSBox directory and reopen the program options dialog.<br>
The language chosen on this page will apply to the default DOSBox installation (see [DOSBox page](FileOptionsDOSBox) of the program options dialog).
- **Installer language**<br>
From this dropdown box you can select the language that should be used in the installer packages. Changing this language will need to change a value in the all users part of the registry and will (under Vista) therefor ask you for admin rights to do this.

**See also:**

[Program options dialog](FileOptions)<br>
[DFendX language editor](ExtrasLanguageEditor)<br>
[DOSBox language editor](ExtrasLanguageEditorDOSBox)
