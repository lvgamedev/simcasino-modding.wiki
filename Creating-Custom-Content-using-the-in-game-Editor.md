# This is a small guide on how to create a custom Picture or Floor/Paint design.
## Finding the editor

To start off load any Profile or create a new Profile, once in the Game (and on any plot) find the "+" button in the respective category.

For a custom picture select any picture frame, in the designer options you'll find all available pictures and the "+" to add a new custom picture:
<p align="center">
<img src="https://raw.githubusercontent.com/lvgamedev/simcasino-modding/main/img/guide-new-picture.png" width="600" />
</p>

For a custom Floor or Paint design select the respective category in the build Menu:
<p align="center">
<img src="https://raw.githubusercontent.com/lvgamedev/simcasino-modding/main/img/guide-new-floor.png" width="600" />
</p>

## Custom content editor 101

After clicking any of the three "+" buttons to open the editor you'll be presented with this view:
<p align="center">
<img src="https://raw.githubusercontent.com/lvgamedev/simcasino-modding/main/img/guide-simple-editor.png" width="600" />
</p>

The Type field now specifies what type of custom content you want to create, you can always switch it now but switching it afterwards is not advised as it may break things in your save. Chose between the three options (Picture, Floor, Paint).

The Grouping field only applies to Floors and Paints, with it you describe in what group your item will later be found. Select the most fitting (e.g. creating a Floor that is wooden you'd select the "(Floor) Wooden" group.

Chose an Image; you can either paste the path into the input or just click the "..." button; it'll open a file browser dialog for you. Chose the file you want to use. The editor will auto resize your pictures, and even auto-generate an icon!

* We recommend an image size of 1024x1024 px and has to be a PNG file. All images are converted to this size, so a matching size will be closer to what you will see in game.
* We recommend Floors and Paints are of size 1024x1024 px and also need to be PNG files.

Once you've added an image go ahead and give your item a name. While most characters would work as an item name please note that they need to be savable as a filename (meaning some characters will be blocked like ":").

More on tiling later (We need to make some nice images first, please standby - you're free to experiment with the sliders tho).

Lastly chose a preview image for your custom item if you don't want to use the automatic one - any picture you import will be converted to 256x256px and will be shown in the respective lists (i.e. picture list or the build menu). It must be PNG.

Once all the things are entered and no errors remain hit the "Create" button, the game will create the necessary data to store your item and reload mods so you can use it immediately :)

Check out the guide on how to [Publish](Publishing-Custom-Content-using-the-in-game-Editor) your content to share your item on the Steam Workshop!

## Editing an existing item

If you're not yet happy with your item you can still change it! Note that changes to the Type and Name fields may cause the item to disappear in your casino, so be wise when to change these!

To Edit an item find it in either the Pictures list or the Build Menu and click the small Steam button on the top left corner. This will open up the same editor you've seen before but with all the data already filled in!
<p align="center">
<img src="https://raw.githubusercontent.com/lvgamedev/simcasino-modding/main/img/guide-edit-item.png" width="600" />
</p>