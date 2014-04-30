To create your own game/story you will have to install ngPAWS in your computer first. Please follow these instructions carefully in order to do so:

### Windows

1. Download the Windows installation package from the [download page](http://www.ngpaws.com/download) and extract it at some folder in your computer. For instance, c:\ngpaws.

2. Go to the _new_game_pack_ folder and edit the "compile.bat" file (right click, click "Edit"). 

3. Go to second line and replace "C:\Program files\ngPAWS\" folder with the one you installed ngPAWS at. Please don't forget the trailing backslash. For instance if you installed at c:\ngPAWS that like should look:

`SET NGPATH=C:\ngPAWS\`

3. From now on, every time you want to start a new game you just have to copy the _new_game_pack_ folder somewhere else and start working in that new folder. For instance you can create a folder "My First game" at "My documents", copy contents of _new_game_pack_ folder,  and start working there.

4. In the new folder where you created the new game, double click on "compile.bat". The game has now been compiled and you should be able to double click the index.html file to see how it works.

[Go to next chapter: The adventure database] (The adventure database)

### Linux (x86)

1. Download the Linux x86 installation package from the [download page](http://www.ngpaws.com/download) and extract it at some folder in your computer. For instance, ~/ngpaws.

2. Go to the _new_game_pack_ folder and edit the "compile.sh" file. 

3. Go to second line and replace "/ngPAWS/" folder with the one you installed ngPAWS at. Please don't forget the trailing slash. For instance if you installed at ~/ngpaws that like should look:

`NGPATH=~/ngpaws`

3. From now on, every time you want to start a new game you just have to copy the _new_game_pack_ folder somewhere else and start working in that new folder. For instance you can create a folder "My First game" at your user home, copy contents of _new_game_pack_ folder,  and start working there.

4. In the new folder where you created the new game, type ./compile.sh . The game has now been compiled and you should be able to start index.html in the same folder with your browser.

If you don't like the idea of having binaries in some folder together with the jsl folder, you can use the NGPAWS_LIBPATH environment var to define the folder where the JSL folder is. So if the jsl folder is at ~/ngpaws then you can do this:

`NGPAWS_LIBPATH=~/ngpaws`

and then move the txtpaws and ngpc binaries to the folder you prefer (~/bin or whatever). Probably you wold like to add the order setting the environment variable to your .bashrc file or similar.

[Go to next chapter: The adventure database] (The adventure database)

### Linux (arm)

There are no binaries generated for Linux arm, though I should be able to do it if there is demand (compiling on a Raspberry Pi).

[Go to next chapter: The adventure database] (The adventure database)
### Mac

There are no binaries generated for Mac, and I don't own any Mac so I won't be able to do it. Anybody who knows how to compile C/C++ can get the sources and do it though.

[Go to next chapter: The adventure database] (The adventure database)