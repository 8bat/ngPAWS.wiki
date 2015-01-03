ngPAWS screen layout it's made of three parts:

![ngpaws layout](http://www.ngpaws.com/wikires/ngpaws_layout.png)

1. The graphics zone (50% height)
2. The text zone (40% height)
3. The input zone (5% height)

As you see there is a 5% intentionally left. 

If you know how to work with CSS, you can change everything in the css file and thus manage to change colors, backgrounds, etc. but you need to know one important thing:

When ngPAWS finds there is no picture in a given location, it will assign the class "hidden" to the graphics DIV, and the class "all_text" to the text DIV. If there is a picture, the "half_text" class will be assigned to the text DIV and the "half_graphics" class to the graphics windows. So in case you need to change anyhting make sure those classes, some of them not used in the index.html file, are updated as well.

This is the way the layout looks when there is no picture: 

![ngpaws layout 2](http://www.ngpaws.com/wikires/ngpaws_layout2.png)

For instance you can change CSS so the graphic zone is left and the text is right, but then you have to change the half_text, all_text, hidden and half_graphics classes accordignly (i.e. affect to width, not height).

Also, we can add our own DIVs to the HTML file while we keep the original ones. Think in a layout like this where the side DIVs are used for displaying some fancy graphics, or (if you you know how to use javascript) to display something else like a graphic view of the inventory or whatever:

![ngpaws layout 3](http://www.ngpaws.com/wikires/ngpaws_layout3.png)

