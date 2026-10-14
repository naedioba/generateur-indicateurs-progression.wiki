# Related tools

The Generator is part of a small toolchain for customizing the progress images of a display, for example the one on the Creality Ender-3 V3 SE 3D printer.

| Step | Tool | Purpose |
| --- | --- | --- |
| 1 | **Progress Indicator Generator** | Creates from scratch a series of 101 circle or bar images (0 to 100%) |
| 2 (if needed) | **Progress Indicator Recolorer** | Changes the colors of an existing series (circles or bars) while keeping its shape |
| 3 | [**TJC TFT Tool**](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish) | Extracts the images from the display's `tjc.tft` file, then rebuilds it with your new images |

## Example: Ender-3 V3 SE display

1. In the Generator, click **Creality preset (92 × 92)**: names become `2527_92x92.png` to `2627_92x92.png`, as in the original display.
2. Set the colors and text, then generate the 101 images.
3. With [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish), extract the images from the original `tjc.tft` file, replace images 2527 to 2627 with yours, then rebuild and check the file.
4. Install it on the printer following the display update procedure.

Always keep a copy of the original `tjc.tft` file so you can go back. Solid colors usually compress better than gradients; keep an eye on the remaining margin reported by TJC TFT Tool.
