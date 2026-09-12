# Profile editor dialog page "Mouse"

On this page you can setup the virtual mouse DOSBox should emulate.

- **Auto lock mouse**<br>If this option is activated the mouse pointer will be locked inside the DOSBox window if you click on it. This can solve some mouse problems when running programs that uses the mouse in windows mode. To free the mouse pointer you have to press `Ctrl`+`F10`.

- **Mouse sensitivity**<br>By changing this value to can setup the mouse sensitivity. A higher value means the mouse will move faster and a lower values will make it move slower.

- **Force 2-button mouse mode** **(*)**<br>DOSBox emulates a virtual 3-button mouse. For most games this works very well but some games need a 2-button mouse. This the mouse moves very strange and cannot be conntrolled in the game, you should try this option.

- **Swap mouse buttons** **(*)**<br>By activating this option you can swap the left and the right mouse button inside DOSBox.

The following options are only shown when the profile uses a current DOSBox Staging installation:

- **DOS mouse model**<br>Selects the emulated DOS mouse. If **Force 2-button mouse mode** is checked, this is locked to 2-button.

- **Move threshold**<br>Minimum movement Staging should report.

- **Driver options**<br>Optional Staging mouse-driver flags: **Immediate**, **Modern** and **No granularity**.

- **Activate PS/2 mouse**<br>Turns on the PS/2 mouse. The other PS/2 controls on this page stay disabled until this is checked.

- **Enable CTMOUSE**<br>When this is on together with **Activate PS/2 mouse**, DFendX mounts `Bin` and runs `ctmouse /P /Y` from autoexec. `/P` forces PS/2; `/Y` is two-button mode.

- **PS/2 mouse model**<br>Selects the emulated PS/2 device.

- **Report rate**<br>How often the PS/2 mouse sends movement packets.

- **VMware mouse**<br>Enables the VMware absolute mouse.

- **VirtualBox mouse**<br>Enables the VirtualBox mouse.

- **BIOS PS/2 mouse services**<br>Turns on BIOS pointing-device services (INT 15h C2) for the PS/2 mouse.

The two options marked with **(*)** are implemented by using the FreeDOS mouse driver. This means FreeDOS must be available to use this options. You can configurate the path to FreeDOS on the [FreeDOS](FileOptionsFreeDOS) page of the [program options](FileOptions) dialog. If the information texts below the two options are displayed in gray, FreeDOS is available. Otherwise the texts will be displayed in red.

**See also:**

[Profile editor dialog](ProfileEdit)
