<table border="0" style="float:right;">
  <tr>
    <td><img align="right" src="images/palette-from-block-v2.png" /></td>
  </tr>
  <tr>
    <th><code>.spr</code> v2 (<i>current</i>)</th>
  </tr>
  <tr>
    <td><img align="right" src="images/palette-from-block-v1.png" /></td>
  </tr>
  <tr>
    <th><code>.spr</code> v1 (<i>deprecated</i>)</th>
  </tr>
</table>
<ul>
  <li><a href="../releases">ALttPNG Releases</a></li>
  <li><a href="../../PNGto4BPP">PNGto4BPP Source</a></li>
</ul>
<br />
<ul>
  <li>Reads in a <code>.png</code> with at most 16 unique colors and can read in an optional palette file
    <ul>
      <li>Palette options
        <ul>
          <li>ASCII-formatted <code>.pal</code> (See <a href="../../PNGto4BPP/tree/master/Example%20palettes">examples</a> for GIMP (includes Krita), Graphics Gale, Paint.NET)</li>
          <li>Binary-formatted <code>.pal</code> (For YY-CHR)</li>
          <li>Read the last block in a the <code>.png</code> for an 8x8 arrangement of the intended indexed palette</li>
        </ul>
      </li>
    </ul>
  </li>
  <li>File name for where to save the <code>.spr</code> (defaults to <code>"filename" (exported).spr</code>)</li>
  <li>Convert!</li>
</ul>
