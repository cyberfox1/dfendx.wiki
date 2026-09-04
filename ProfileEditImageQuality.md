# Profile editor dialog page "Image Quality"

On this page you can setup extra image-processing options. The controls are only enabled when the profile uses a current DOSBox Staging installation.

- **Deinterlacing**<br>
Selects how Staging deinterlaces the image (`off`, `on`, `light`, `medium`, `strong`, `full`).
- **Dedithering**<br>
Turns Staging dedithering on or off.
- **CRT colour profile**<br>
Selects the CRT colour profile Staging should emulate (`auto`, `none`, `ebu`, `p22`, `smpte-c`, `philips`, `trinitron`).
- **Colour space**<br>
Selects the output colour space (`srgb`, `display-p3`, `dci-p3`, `dci-p3-d65`, `modern-p3`, `adobe-rgb`, `rec-2020`).
- **Integer scaling**<br>
Selects integer scaling (`auto`, `vertical`, `horizontal`, `off`).
- **Enable image adjustments**<br>
When this is checked, Staging image adjustments are written. Brightness, contrast, saturation and colour temperature stay disabled until this is on.
- **Brightness**, **Contrast**, **Saturation**<br>
Numeric adjustment values used when image adjustments are enabled.
- **Colour temperature**<br>
Colour temperature used when image adjustments are enabled (`auto`, or a Kelvin value such as `6500`).

**See also:**

[Profile editor dialog](ProfileEdit)
[Graphics](ProfileEditGraphics)
