# Program options dialog page "DOSBox Advanced Features"

This page will only be visible if the advanced setup mode is selected at the bottom of the program options dialog.

On this page you can activate some DFendX configuration options the normal DOSBox builds cannot handle. You should not activate one of this settings unless you are using a build of DOSBox that supports them.

- **Mounts editor features**<br>In this box you can activate extra options in the [mount dialog](ProfileEditDrives) not supported by the default DOSBox build.

  - **Allow multiple floppy images per drive**<br>If this option is activated the [mount dialog](ProfileEditDrives) will offer to mount multiple floppy images for one virtual drive. You can swap between the images in DOSBox by pressing `Ctrl`+`F4`.

  - **Activate PhysFS tab**<br>The Phys file system allows to mount zip files in DOSBox as drives. DOSBox will use the zip files as read only file systems and will perform all write operation into another folder. With this checkbox you can activate the PhysFS function in the [mount dialog](ProfileEditDrives).

- **Graphics setup features**<br>In this box you can activate several extended graphical features in the [profile editor](ProfileEdit) not supported by the default DOSBox build.

- **Sound setup features**<br>In this box you can activate one extended sound feature in the [profile editor](ProfileEdit) not supported by the default DOSBox build.

- **Printer setup features**<br>The default DOSBox build does not support printing. If you activate the checkbox in this field, DFendX will offer you some printer setup options in the [profile editor](ProfileEdit).

- **Network setup features**<br>In this box you can activate NE2000 emulation setting on the [Network](ProfileEditNetwork) page of the profile editor.

**See also:**

[Program options dialog](FileOptions)
