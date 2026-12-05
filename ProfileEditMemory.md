# Profile editor dialog page "Memory"

On this page you can setup how much memory and what kind of memory DOSBox should give to the game.

- **Memory (in MB)**<br>
In the box you can enter the total number of MB DOSBox should give to the game you want to run.
- **Use XMS memory**<br>
By activating this checkbox you activate the XMS support inside DOSBox. If the game you want to run wants to use XMS memory, all you have to do is activating this checkbox. (There is no need to install a separate memory manager like EMM386 etc.) You should always keep this option activated unless the game you want to run has problems when XMS memory is activated.
- **Use EMS memory**<br>
By activating this checkbox you activate the EMS support inside DOSBox. If the game you want to run wants to use EMS memory, all you have to do is activating this checkbox. (There is no need to install a separate memory manager like EMM386 etc.) You should always keep this option activated unless the game you want to run has problems when EMS memory is activated.
- **Use UMB memory**<br>
By activating this checkbox you activate the UMB support inside DOSBox. If the game you want to run wants to use UMB memory, all you have to do is activating this checkbox. (There is no need to install a separate memory manager like EMM386 etc.) You should always keep this option activated unless the game you want to run has problems when UMB memory is activated.

- **Use DPMI**<br>Turns the built-in DPMI host for DOS extenders on or off.

- **Use Loadfix**<br>
If you have problems running some game you can try to activate this option. It will reduce the amount of memory available to programs running in DOSBox because some games have problems if there is too much available memory.
- **Use DOS32A extender** **(*)**<br>
If the game you want to run uses some DOS extender like DOS4/GW you can replace the DOS extender by DOS32A which is faster than most of the other extenders. DFendX will show you via an icon right to the checkbox if the game you want to run uses a DOS extender or not. You should only activate this option if the game you want to uses a DOS extender.

The option marked with **(*)** is implemented by using the FreeDOS DOS32A extender. This means FreeDOS must be available to use this options. You can configurate the path to FreeDOS on the [FreeDOS](FileOptionsFreeDOS) page of the [program options](FileOptions) dialog. If the information text below the option is displayed in gray, FreeDOS is available. Otherwise the text will be displayed in red.

**See also:**

[Profile editor dialog](ProfileEdit)
