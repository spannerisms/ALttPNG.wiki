<img align="right" src="images/palette-from-block.png" />
<ul>
  <li>Reads in a <code>.png</code> with at most 16 unique colors and can read in an optional palette file
    <ul>
      <li>Palette options
        <ul>
          <li>ASCII-formatted <code>.pal</code> (See <a href="../tree/master/PNGto4BPP/Example%20palettes">examples</a> for GIMP, Graphics Gale, Paint.NET)</li>
          <li><s>Binary-formatted <code>.pal</code> (For YY-CHR)</s> <b><i>Not Yet Implemented</i></b></li>
          <li>Read the last block in a the <code>.png</code> for an 8x8 arrangement of the intended indexed palette</li>
        </ul>
      </li>
    </ul>
  </li>
  <li>File name for where to save the <code>.spr</code> (defaults to <code>"filename" (exported).spr</code>)</li>
  <li>Convert!</li>
</ul>
