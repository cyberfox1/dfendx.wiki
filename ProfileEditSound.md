# Profile editor dialog page "Sound"

On this page you can configurate the sound settings for DOSBox or ScummVM.

## For DOSBox profiles

- **Activate sound**<br>If this option is deactivated the whole sound support inside DOSBox will be disabled and all other options will have no effect.

- **Mixer**<br>In this box you can setup the DOSBox internal mixer. DOSBox will collect the sound output of the game in its mixer and send it in the given format to the real sound card. In most cases the default values should not be changed.

- **Activate PC speaker** and **PC speaker sample rate**<br>If this option is activated DOSBox will emulate a virtual PC speaker for the games. The sounds a game want to play though the virtual speaker device will be redirected to the real sound card.

- **Tandy speaker** and **Tandy speaker sample rate**<br>By changing this settings you can influence the Tandy speaker emulation. In most cases the default values should work very well.

- **Activate Disney Sounds Source**<br>By checking this option you can activate the Disney Sounds Source support.

- **LPT DAC**<br>Selects the parallel-port DAC device, including Disney.

- **PC speaker filter** and **LPT DAC filter**<br>Filter modes for the PC speaker and LPT DAC.

- **Swap stereo**<br>Swaps the left and right mixer channels.

- **Sample accurate**<br>Uses sample-accurate mixing.

- **DC bias correction**<br>Removes DC bias from the mixer output.

- **Compressor**<br>Mixer compressor.

- **Crossfeed**<br>Mixer crossfeed.

- **Reverb**<br>Mixer reverb.

- **Reverb Mix**<br>Dry/wet mix level for mixer reverb.

- **Chorus**<br>Mixer chorus.

- **Chorus Mix**<br>Dry/wet mix level for mixer chorus.

- **Activate PIT Timer**<br>Starts PIT channel 2 with its gate enabled at startup for games that read it without initializing it first.

- **Activate PS/1 audio**<br>Turns on IBM PS/1 audio emulation.

- **PS/1 sample rate**<br>Sample rate for PS/1 audio.

- **Activate WSS**<br>Turns on Windows Sound System (CS4231) emulation.

## For ScummVM profiles

- **Music volume**, **Speech volume** and **SFX volume**<br>These boxes set the music, speech and sound-effect levels (0 to 255).

- **Sample rate**<br>From this dropdown box you can select the output sample rate (11025, 22050 or 44100).

- **Music driver**<br>From this dropdown box you can select the music / MIDI backend ScummVM should use.

- **AdLib emulator**<br>From this dropdown box you can select which AdLib emulator ScummVM should use. This box is shown when the music driver is AdLib.

- **Synth settings**<br>Gain plus a SoundFont file (when the music driver is FluidSynth) or an MT-32 ROM directory (when the music driver is mt32).

- **True Roland MT-32 (disable GM emulation)**<br>If this option is activated, ScummVM treats the MIDI device as a real MT-32 instead of General MIDI.

- **Enable Roland GS mode for MIDI playback**<br>If this option is activated, Roland GS extensions are used for MIDI playback.

- **Enable combination of Adlib and native MIDI**<br>If this option is activated, AdLib and native MIDI can be used together.

- **Mute speech**<br>If this option is activated, speech output is muted.

**See also:**

[Profile editor dialog](ProfileEdit)
