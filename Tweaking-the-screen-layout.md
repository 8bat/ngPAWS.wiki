ngPAWS screen layout it's made of three parts:

![ngpaws layout](http://www.ngpaws.com/wikires/ngpaws_layout.png)

1. The graphics zone (50% height, in red)
2. The input zone (5% height, in green)
3. The text zone (rest, in blue)

If you know how to work with CSS, you can change everything in the css file and thus manage to change colors, backgrounds, etc. but you need to know one important thing:

When ngPAWS finds there is no picture in a given location, it will assign the class "hidden" to the graphics DIV, and the class "all_text" to the text DIV. If there is a picture, the "half_text" class will be assigned to the text DIV and the "half_graphics" class to the graphics windows. So in case you need to change anyhting make sure those classes, some of them not used in the index.html file, are updated as well.

This is the way the layout looks when there is no picture: 

![ngpaws layout 2](http://www.ngpaws.com/wikires/ngpaws_layout2.png)

For instance you can change CSS so the graphic zone is left and the text is right, but then you have to change the half_text, all_text, hidden and half_graphics classes accordignly (i.e. affect to width, not height).

Also, we can add our own DIVs to the HTML file while we keep the original ones. Think in a layout like this where the side DIVs are used for displaying some fancy graphics, or (if you you know how to use javascript) to display something else like a graphic view of the inventory or whatever:

![ngpaws layout 3](http://www.ngpaws.com/wikires/ngpaws_layout3.png)

Also, there are some layers that appear sometines which have their own css styles:

- Block layer ([[BLOCK]] condact)
- Transcript layer (que aparece con el condacto [[TRANSCRIPT]] condact)
- Anykey layer ([[ANYKEY]], [[GETKEY]], etc. condacts)

We can change the css styles if we want those layer to have a different look.

Finally, there is a class named feedback, that defines how the player orders look when they are copied in the text window.

## Themes

ngPAWS comes with a folder named "themes" where you can find some simple but different themes for your games, in general, you only have to copy each theme folder content into your game folder to make it look like the theme sample (see pictures in the folder).
