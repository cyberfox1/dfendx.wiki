# Make archive file package

By using this function you can pack a complete game (program files, profile, data folder, captured screenshots) into a single archive file for archiving. You can install a game stored in such an archive file at any time again via the menu item "[Import archive file](FileImportZip)" from the "File" menu or by simply dragging the archive file to the DFendX program window.

The archive packages are very good for long term archivating (better than the [exe installers](ProfileMakeInstallerPackage)) because an archive package can also be used without DFendX: Besides the game files the archive file will not only contain the DFendX profile file but also a DOSBox `conf` file. This means the game and its DOSBox configuration will still be usable in the late future even without DFendX.

Without any external helper program DFendX is supporting the archive file formats `zip` und `7z`. On the page [Archiving programs](FileOptionsZipPackers) of the program options dialog you can set up external packing program so DFendX can read and write more archive file formats.

**See also:**

[Make installer package](ProfileMakeInstallerPackage)
