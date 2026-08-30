# Profile editor dialog page "MIDI"

On this page you can setup the virtual MIDI device emulated by DOSBox. Unless you have problems using the MIDI support in some games you should not change any settings here. In particular you should keep one of the values "default" or "win32" in the "MIDI device" dropdown box.

- **Type**<br>
From this dropdown box you can select the MPU-401 type DOSBox should emulate.
- **Additional settings**<br>
The text entered here is passed to DOSBox as extra MIDI configuration. If you click **Select MIDI device from device manager**, a list of Windows MIDI devices is shown; clicking a device adds it to this field. If no device is selected, the Windows default MIDI device will be used.
- **Synth settings**<br>
Gain plus a SoundFont file (when the MIDI device is a soundfont) or an MT-32 ROM directory (when the MIDI device is mt32).
- **MT32 settings**<br>
**Mode**, **Time** and **Level** set the MT-32 reverb. **Model** selects the emulated MT-32 hardware.

**See also:**

[Profile editor dialog](ProfileEdit)
