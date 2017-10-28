* [ALttPNG Releases](../releases)
* [SpriteFilter Source](../../SpriteFilter)

<br />

* Reads in a `.spr`, applies different visual filters, saves as new file
* Filters
  * Static
    * Add random colored pixels (default: not index 0 (transparent))
  * Index Swap
    * Reverse the palette
  * Line shift
    * Even rows to the right and odd rows to the left by 1 pixel each
  * Palette shift
    * Shift palette to the right (default: 5)
  * Row swap
    * Swap even and odd rows
  * Column swap
    * Swap even and odd columns
  * Buzz swap
    * Apply Row swap & Column swap
  * X-squish
    * Squish horizontally
  * Y-squish
    * Squish vertically
* Apply to save!
