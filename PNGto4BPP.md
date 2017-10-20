<img align="right" src="images/palette-from-block.png" />
* Reads in a `.png` with at most 16 unique colors and can read in an optional palette file
  * Palette options
    * ASCII-formatted `.pal` (See [examples](../tree/master/PNGto4BPP/Example%20palettes) for GIMP, Graphics Gale, Paint.NET)
    * ~~Binary-formatted `.pal` (For YY-CHR)~~ ***Not Yet Implemented***
    * Read the last block in a the `.png` for an 8x8 arrangement of the intended indexed palette
* File name for where to save the `.spr`
* Convert!
