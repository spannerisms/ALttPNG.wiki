-Settings-

Open up Link's spritesheet; it should look like this (picture)
Increase the -percentage- (picture) to either 500 or 600 percent; this zooms in the picture for easy drawing.
Next, click on Custom-Grid, and select 16x16. (picture) 
Now Link has lines crossing his spritesheet, conveniently showing the barriers of the cells with the exceptions of a few animations. If the regular cells' barriers are crossed by a black line, as an example, that black line will intrude on the next cell. This can be seen most often with falling sprites.
Now that your barriers are visible, let's take a look at your toolset.
[(p)=picture]

-Tools-

-Drawing-

-Pen- 

(p)Your most basic drawing tool. Right clicking on a pixel will eyedrop that color to use.

-Flood Fill- 

(p)Fills a selection with color. If nothing is selected, it will fill whatever color you click on, stopping at any other color

-Connect Line- 

(p)A pen that lets you make straight lines. Left clicking will make you able to create a new angle; to stop drawing straight lines right click on your stopping point(p)

-Rectangle, Oval-
 
(p)Make an outline in either a rectangle or oval shape.

-Filled Rectangle, Oval- 

(p)Make a solid color rectangle or oval. The former is good for removing unused cells (the provided Link.gal file does not have these unused cells)

-Selection Tools-

-Color Selection- 

(p)Click on a color, and all of that color will be selected. If used with Edit--Fill--Use Current Color you can change that color to use a different one on the palette. This is useful if you don't particularly like where a color is on the palette. Be careful that the color you change/switch out aren't the same. For example, if you change Link's hair to red, then want to make his shoes pink, using Color Selection for the red will select both his hair and shoes. (p?)At that point, using Flood Fill would be the way to go.

-Rectangular Selection- 

Select a rectangular shape. Nice for copy/pasting parts of cells to use on another.

-Oval Selection- 

Select an oval shape. Nice for copy/pasting things like head cells.
Both Rectangular and Oval Selections have a grid thingy(spanda plz word for me)that let you reduce the size as well as rotate the selection(p)

-Lasso- 

Select by drawing around what you want to select. Not very useful in spriting due to the small compact cells, but if you want to send over just a part of the shirt or similar it can have some use.

-Tips-

-Oops, I Messed Up-

If you mess up drawing, either pressing Control-Z or selecting an earlier time(word?)will revert it. Whoo!(p)

-Palette-

The first thing you must do is decide what colors you would like to use for whomever you are working on; the game can handle from RGB 0,0,0 (black) to 248,248,248 (white) and any color a multiple of 8 in between. While picking a color consult the (NPC Guide/your palette page) to make sure it won't make NPCs look too weird. They can change and still look fine, and that's awesome! That page also has general palette tips.
To change palette colors in GraphicsGale, simply click on it on the palette, and use the sliders to change colors.(p) If you know the RGB of the color you want, feel free to plug that in too. Again, try to use multiples of 8 so when it is translated into the game the color won't deviate too much from your original color.

-Make your Design- 

After you get a basic palette down, design your sprite. Draw your sprite for facing forward, to the side, and from the back. These three poses will be your bases for your entire project, so nail the design now so it won't be a headache later.

-Save your Palette-

After you're satisfied with your design and the palette it's using, save your file as SpriteName.gal.(p) 
For your palette, click on the down arrow on the palette dock(p) and select Save Palette. Save your palette as SpriteName_Green.pal as this is your green mail, most likely.(p)

-Create the Mail Colors-

Now that you've saved your Green Mail colors, decide what part of the palette you would like to change per mail and change it to what colors you desire. It is recommended to go by the Green/Blue/Red system, but if your sprite has other upgrade colors that function in the same way (Like Samus's Gravity and Phazon Suits) that would be more suitable for authenticity's sake. Once you have your Blue Mail colors, save the palette as SpriteName_blue.pal and then SpriteName_red.pal for when you get your Red Mail palette organized. You can work on the Bunny sprite and its palette now or later; if you do it now, name it SpriteName_bunny.pal. Having it named like that will be easy to know what sprite and what palette the file is for easy access later.

-The Grind-

Under the same down arrow as before, select Load Palette. Then select Load from File(p) and load up your SpriteName_green.pal file. Save! 
Now you have the bases covered to start the grind of sprite drawing. Make sure all your sprites match the back, front, or side base you created in your design.

-Finishing Up-

-The Whole Palette-

After all the palettes are done, the grind is completed, it looks good, you're ready for this to be tested! First and foremost, we're going to make this a .png file that can be used to create a Sprite File.
Click on the All Frames tab and select Color Depth.(p) Select 8bpp (256 colors). We don't need that many, but it's the option GraphicsGale gives us.
Next, load up the palette file for your blue mail; drag to select the blue mail palette, then paste it on the second row of the main palette(p)
Do the same for your red and bunny palettes, using the third and fourth rows respectively.(p)

-The Palette Square-

Next, go to the bottom corner, where you see an 8x8 square with the green mail palette placed. That is where you're going to place all four palettes(p). Place the other palettes in the same style(word) as your green mail palette. The transparency color for the blue and red mails will be your glove colors, if you chose to use that index. Feel free to pick those colors now. The end result should look something like this: (p)

-Saving the .png-

Go to File--Export. Make sure the drop down menu says Multiple Files (even though we're only doing one) and give it a name you'll remember. Make sure the file type is .png(p)
After clicking OK, it'll ask you where to export the file to. After you choose, it's now saved as a .png file! Save your .gal file one last time; you'll want easy access if you need to fix something or make enhancements.
Run it through the PNG to 4BPP program or ZSpriteTools to create a .zspr file. The latter can show any glaring errors in animation if there are any. If you have any questions about design feel free to ask the Sprite Dev channel!