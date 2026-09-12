# Profile editor dialog page "MIDI"

On this page you can setup the virtual MIDI device emulated by DOSBox. Unless you have problems using the MIDI support in some games you should not change any settings here.

- **Type**<br>From this dropdown box you can select the MPU-401 type DOSBox should emulate.

- **MIDI device**<br>From this dropdown box you can select the MIDI backend. The list depends on the DOSBox installation chosen for the profile.

- **Additional settings**<br>The text entered here is passed to DOSBox as extra MIDI configuration. If you click **Select MIDI device from device manager**, a list of Windows MIDI devices is shown; clicking a device adds it to this field. If no device is selected, the Windows default MIDI device will be used.

- **Synth settings**<br>Gain plus a path: a SoundFont file when the MIDI device is a soundfont, or a ROM directory when the MIDI device is mt32 or soundcanvas.

- **SC-55 filter**<br>This checkbox is only shown when the profile uses a current DOSBox Staging installation and the MIDI device is soundcanvas.

- **MT32 settings**<br>Shown when the MIDI device is mt32 or soundcanvas. **Model** selects the emulated MT-32 or Sound Canvas hardware. **Mode**, **Time** and **Level** set the MT-32 reverb and are disabled for Sound Canvas.

- **FluidSynth Settings**<br>Shown when the MIDI device is a soundfont. **Chorus**, **Reverb**, **Filter** and **Driver** configure FluidSynth.

- **MIDI Port**<br>MPU-401 base port.

- **MIDI IRQ**<br>MPU-401 interrupt.

- **Sample Rate**<br>MIDI sample rate.

**See also:**

[Profile editor dialog](ProfileEdit)
