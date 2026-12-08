# Profile editor dialog page "Graphics"

On this page you can setup the virtual graphic card DOSBox or ScummVM should emulate.

## For DOSBox profiles

- **Window resolution**<br>In this dropdown box you can select the resolution you want to use if DOSBox is running in window mode. "Original" means using the resolution the game uses without scaling. In all other cases DOSBox is upscaling the game resolution to the chosen resolution.

- **Fullscreen resolution**<br>In this dropdown box you can select the resolution you want to use if DOSBox is running in fullscreen mode. "Original" means using the resolution the game uses without scaling. In all other cases DOSBox is upscaling the game resolution to the chosen resolution.

- **Window viewport**<br>Sets the maximum drawable viewport area for DOSBox Staging profiles. Depending on the selected mode, additional numeric fields appear beside this box:

    - **off:** Leaves the viewport unset (uses Staging's default).

    - **fit:** Fits the viewport into the available window or screen.

    - **fixed:** Uses a fixed viewport size entered in **Width** and **Height** (in logical pixels, not larger than the desktop).

    - **percent:** Sizes the viewport as a percentage of the desktop size entered in **Amount (%)** (1 to 100).

    - **relative:** Scales a 4:3 viewport horizontally and vertically by the percentages entered in **Width (%)** and **Height (%)** (20 to 300).

- **Start in fullscreen mode**<br>If this option is activated, DOSBox will start in fullscreen mode. Otherwise it will start in window mode.

- **Use double buffering**<br>If this option is activated double buffering will be activated in fullscreen mode. Activation this option can cause or solve some graphic problems depending on your video driver, your operation system and the game you want to run.

- **Keep correct aspect**<br>Aspect correction is useful for games that uses the 320x200 mode with non-square pixel. If a game using this mode is displayed on a modern screen using a mode with regular square pixel it looks stretched. Aspect correction stretches the image vertically so the 320x200 will become 320x240 and it looks better depending on the interpolation algorithm.

- **Render**<br>From this dropdown box you can choose the output method DOSBox should use to display the content of its window (this means the way DOSBox will communicate with the Windows device driver). The default value is "surface". The best render method depends on your video driver and operating system.

- **Video card**<br>From this dropdown box you can select the graphic card type you want DOSBox to emulate. For most games "vga" should work fine. Only if the game requieres some special graphic card you should select some other video card type. Note that "vga" fully supports most cga modes, so you should be able to leave DOSBox in vga mode for playing most cga games.

- **Pixel shader**<br>From this dropdown box you can select the pixel shader program to use. The pixel shader programs offered in this box are `fx` files in the `Shaders` subdirectory of the directory of the chosen DOSBox installation.****

- **Settings for VGA class machines**<br>This box is shown when VGA chipset settings are enabled on the [DOSBox Advanced Features](FileOptionsDOSBoxCVSFeatures) page. **VideoRAM (in KB)** sets the video memory size for VGA-class machines. **VGA chipset** is disabled; the chip type is selected with **Video card**.

- **Scale**<br>From this dropdown box you can select the scale algorithm to use when displaying a game in a higher resolution than the game uses. The best scaling mode depends on the game you want to use. In general modes at the top of the list tend to be faster and modes at the bottom tend to produce smoother images.

- **Frameskip**<br>In this box you can select how many frames DOSBox should skip when showing the game frames. Skipping frames makes the running a game faster. The frameskip is not based on the games frames per second (fps), but on the screen refresh rate, which is 70 fps for most modes and 60 fps for 640*480 VGA modes. A frameskip of one means 35 / 30 fps, a frameskip of two means 23.3 / 20 fps and three means 17.5 / 15 fps.

- **Text mode lines**<br>In this box you can select how many text lines DOSBox should use in text mode (on the command line for example). The default value is 25.

- **Presentation Mode**<br>This dropdown box is only shown when the profile uses a current DOSBox Staging installation. It selects how Staging presents the image (auto, DOS rate or host rate).

- **Refresh Rate**<br>This dropdown box is only shown when the profile uses a current DOSBox Staging installation. It selects the DOS refresh-rate handling Staging should use together with Presentation Mode.

The settings marked with **(*)** are only visible if the corresponding DOSBox Advanced Features are enabled on the [DOSBox Advanced Features](FileOptionsDOSBoxCVSFeatures) page of the [program options](FileOptionsDOSBox) dialog. The official DOSBox 0.72 build delivered with DFendX does not support these special settings.

## For ScummVM profiles

- **Filter**<br>From this box you can select the method ScummVM should use for up scaling the game graphics to your physical resolution. Choosing a filter clears the Scaler and Scale factor boxes.

- **Render mode**<br>In the box you can setup the graphical card ScummVM should emulation. In most cases the default value "default" will lead to good results.

- **Start in fullscreen mode**<br>If this option is activated, ScummVM will start in fullscreen mode. Otherwise it will start in window mode.

- **Keep correct aspect**<br>Aspect correction is useful for games that uses the 320x200 mode with non-square pixel. If a game using this mode is displayed on a modern screen using a mode with regular square pixel it looks stretched. Aspect correction stretches the image vertically so the 320x200 will become 320x240 and it looks better depending on the interpolation algorithm.

- **Graphics mode**<br>From this dropdown box you can select the ScummVM graphics backend (the way ScummVM draws its window).

- **Scaler**<br>From this dropdown box you can select the ScummVM scaler. Choosing a scaler clears the Filter box.

- **Scale factor**<br>From this dropdown box you can select how much the scaler should enlarge the image.

- **Stretch mode**<br>From this dropdown box you can select how ScummVM stretches the game image to the window or screen.

- **Shader**<br>In this box you can enter or browse for a shader file ScummVM should use.

- **Filter graphics**<br>If this option is activated, ScummVM applies extra graphics filtering.

- **V-Sync**<br>From this dropdown box you can turn vertical sync on or off for 3D games, or leave it at the default.

- **Game 3D renderer**<br>From this dropdown box you can select the renderer ScummVM should use for 3D games.

- **3D Anti-aliasing**<br>From this dropdown box you can select the anti-aliasing level for 3D games.

**See also:**

[Profile editor dialog](ProfileEdit)
[Image Quality](ProfileEditImageQuality)
