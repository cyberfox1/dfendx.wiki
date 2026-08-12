# Program options dialog page "Automatic game configuration"

This page will only be visible if the advanced setup mode is selected at the bottom of the program options dialog.

On this page you can set up when DFendX should configurate a game completely automatically.

- **Archive file import: Do not show dialog if the game can be identified by an auto setup template**<br>
If this option is checked DFendX will not show any dialog if a game which is going to be imported via [File|Import|Archive](FileImportZip) or via drag&drop can be identified by an auto setup template. If there is no matching auto setup template the dialog to select a template will be shown anyway.<br>
(Default value for this option: on)
- **Wizard mode**<br>
In this box you can select how many questions the profile wizard should ask when added a new game. It can show the pages for selected a profile and for entering game meta information always, only if there is no matching auto setup template or never.<br>
(Default value for this option: "Only setup game automatically if matching auto setup template exists")
- **Program file names to identify games that need to be installed**<br>
If there is only one program file matching to one of the records in this list DFendX will suggest to import the game using the game installation support.

**See also:**

[Program options dialog](FileOptions)
