# Mod Installation
To use custom color palettes, you'll first need to install [Prism Melody](https://github.com/Makarew/Prism-Melody/releases/latest). Extract the "Mods" and "Plugins" folders from the .zip file into the root of your Idol Showdown installation, next to the .exe.

To add color palettes, you'll need to place two .txt files in "Idol Showdown/Plugins/Palettes". The files should start with the character's name, a number denoting the outfit that will be replace, and either "in" or "out". 

# Creating A Color Palette

In Idol Showdown Studio, you'll find a dropdown called "Idol Showdown". Press that, navigate to "Pallete Editor", and select a character. The Pallete Editor for that character will pop up. At the top of the editor, you'll have a dropdown to select the outfit you want to replace. On the left, you'll have a sprite for the character. This colors on the sprite will change as you make your edits. On the right, you have a list of colors. They all correspond to a color on the character's sprite. Click the color to bring a color wheel, or press the eye dropper to the right of the color to select any color currently on your screen.

If you want to start over, or the editor has an error, press "Reset Colors" at the bottom. This will bring the editor back to its default state.

Once you're done creating your color palette, press "Export" at the bottom of the editor. This will create two .txt files in the "Export" folder. You can find this in the "Project" panel on the right of the main Unity window. The .txt files should have the format of character name, outfit number, and either in or out. Changing this format will cause Prism Melody to be unable to load the color palette. The only time you should edit the file names are if you want to change the outfit the color palette is applied to.

Both of these files are needed for the color palette to work properly. You'll place these in "Idol Showdown/Plugins/Palettes".

If you ever want to load a color palette to edit it furthur, the "out" file will need to be in the "Export" folder. Open the Palette Editor for that character, select the outfit that color palette is for, and press "Load Current Outfit Colors".