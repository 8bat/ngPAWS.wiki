**PLAYVIDEO "filename" loopcount settings**

Will display the video filename.mp4, filename.ogg or filename.webm at the picture window. The file should be located in the "dat" folder of your game. Most modern browser support mp4 format (that should be H.264 encoded), but it's a good idea to store it as ogg or webm as well. ngPAWS will decide wich file to play if more than one avaliable, depending on browser compatibility.

If your video doesn't have music you may consider using a more cross-browser compatible solution as an animated GIF as location picture, or use [[PICTURE]] condact to show an animated GIF.

You should specify how many times the video should be played (in loop), if you specify 0 times the video will be played forever.

Settings, for the time being, can only be two values:

1 : Video can be stopped by player by pressing Esc key.
2 : Video can not be stopped by player

