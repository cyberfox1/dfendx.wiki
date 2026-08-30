# Profile editor dialog page "Sound"

On this page you can configurate the sound settings for DOSBox or ScummVM.

## For DOSBox profiles

- **Activate sound**
If this option is deactivated the whole sound support inside DOSBox will be disabled and all other options will have no effect.<br><br>
- **Mixer**
In this box you can setup the DOSBox internal mixer. DOSBox will collect the sound output of the game in its mixer and send it in the given format to the real sound card. In most cases the default values should not be changed.<br><br>
- **Activate PC speaker** and **PC speaker sample rate**
If this option is activated DOSBox will emulate a virtual PC speaker for the games. The sounds a game want to play though the virtual speaker device will be redirected to the real sound card.<br><br>
- **Tandy speaker** and **Tandy speaker sample rate**
By changing this settings you can influence the Tandy speaker emulation. In most cases the default values should work very well.<br><br>
- **Activate Disney Sounds Source**
By checking this option you can activate the Disney Sounds Source support.<br><br>

## For ScummVM profiles

- **Music volume**, **Speech volume** and **SFX volume**
These boxes set the music, speech and sound-effect levels (0 to 255).<br><br>
- **Sample rate**
From this dropdown box you can select the output sample rate (11025, 22050 or 44100).<br><br>
- **Music driver**
From this dropdown box you can select the music / MIDI backend ScummVM should use.<br><br>
- **AdLib emulator**
From this dropdown box you can select which AdLib emulator ScummVM should use. This box is shown when the music driver is AdLib.<br><br>
- **Synth settings**
Gain plus a SoundFont file (when the music driver is FluidSynth) or an MT-32 ROM directory (when the music driver is mt32).<br><br>
- **True Roland MT-32 (disable GM emulation)**
If this option is activated, ScummVM treats the MIDI device as a real MT-32 instead of General MIDI.<br><br>
- **Enable Roland GS mode for MIDI playback**
If this option is activated, Roland GS extensions are used for MIDI playback.<br><br>
- **Enable combination of Adlib and native MIDI**
If this option is activated, AdLib and native MIDI can be used together.<br><br>
- **Mute speech**
If this option is activated, speech output is muted.<br><br>

**See also:**

[Profile editor dialog](ProfileEdit)
