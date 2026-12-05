# Profile editor dialog page "SoundBlaster"

On this page you can setup the virtual SoundBlaster card. The settings on this page should match to the settings you have selected in the game setup program for the sound output.

### Meaning of the "Type" dropdownbox

| **Type** | **Name** | **Bits** | **Stereo** |
| --- | --- | --- | --- |
| none | SoundBlaster emulation disabled |  |  |
| sb1 | SoundBlaster ver. 1.0 | 8 | no |
| sb2 | SoundBlaster ver. 2.0 | 8 | no |
| sbpro1 | SoundBlaster Pro ver. 1.0 | 8 | yes |
| sbpro2 | SoundBlaster Pro ver. 2.0 | 8 | yes |
| sb16 | SoundBlaster 16 | 16 | yes |
| awe32 | Sound Blaster AWE32 | 16 | yes |

The type list depends on the DOSBox installation selected for the profile. Extra types can include `sb16vibra`, `pas`, `pasplus` and `pas16`.

- **Use mixer**<br>Turns the Sound Blaster mixer on or off.

- **Activate CMS**<br>Turns Creative Music System / Game Blaster emulation on or off.

- **Activate Goldplay**<br>Enables Goldplay DMA playback emulation.

- **AdLib Gold Surround**<br>Enables the AdLib Gold surround module when the OPL mode is set to AdLib Gold.

- **Filter**<br>Sound Blaster output filter.

- **Filter always on**<br>Keeps the filter applied even when the game does not request it.

- **Warmup**<br>Sound Blaster warmup time.

- **Memory size (KB)**<br>Emulated AWE32 sample RAM. Shown when the Sound Blaster type is AWE32.

- **ROM file**<br>Path of the AWE32 GM ROM dump. Shown when the Sound Blaster type is AWE32.

**See also:**

[Profile editor dialog](ProfileEdit)
