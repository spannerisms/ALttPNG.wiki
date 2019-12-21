# Easy Create Link Sprites With .pngs

## Necessary Downloads

### We’re assuming GIMP here, you can use any image-editing program but we have a limited supply of the handy layered-template for Link

1. Download [GIMP](http://www.gimp.org/) (image editing program) if you do not already have it
1. Download this [.xcf file](https://drive.google.com/file/d/1TH9qoozCtxEQ9WR5dyk359_SySlNrV1S/view?usp=sharing) (GIMP template)
1. Download [ALttPNG](https://github.com/fatmanspanda/ALttPNG/releases) (converts PNGs to .spr or patches .sfc files)
1. ROM to patch - Use the Google (see “VT Generator Crash Course” for more information)
1. [Snes9x](http://www.snes9x.com/downloads.php) (emulator)

## Optional Downloads

1. Download [SpriteAnimator](https://github.com/fatmanspanda/SpriteAnimator/releases) or [SpriteSomething](https://github.com/Artheau/SpriteSomething/releases) to easily test your sprites without opening an emulator

## Sprite Creation

1. Open GIMP
1. Open the .xcf file
1. Note the bottom right corner: it is your sprite’s palette! Ensure all of the set of colors there matches the colors you use.
1. Each set of two rows represents the colors for when link has a different mail (green, blue, red, bunny)
1. Edit the file with reckless abandon! I recommend mainly using the pencil tool with the brush set to 1 pixel. Note that Ctrl-click switches the pencil into color select mode!
1. The background color (pure black) will be rendered as see-through in ALttP, use the dark outline color for outlines
1. When you wanna check your work
1. Export the image to .png
1. Open ALttPNG
1. Select your exported .png file
1. Ensure “Extract from last block of PNG” is selected for the second drop down
1. Enter a path to an .spr file or ROM file (the .spr file does not have to exist yet)
1. Hit Convert!
1. If you patched a ROM, open it in Snes9x
1. If you created an .spr file, open it in SpriteAnimator
1. You’ve managed to finish your sprite! Congrats! To submit it for testing, let people in the Discord (A Link to the Past Randomizer -> #sprite-dev) know so someone can (hopefully) volunteer to test it
