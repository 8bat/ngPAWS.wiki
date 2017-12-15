**BEEP sfxno channelno times**

Plays sound whose resource number is sfxno via channel channelno (1-16) as many times as "times" parameter shows.

If times=0 then it plays the sound/music in an endless loop.

Note: BEEP is a legacy condact whose logic has changed, please see below for original logic:

See also:

* [SILENCE](SILENCE)
* [FADEOUT](FADEOUT)
* [FADEIN](FADEIN)

***

> BEEP duration pitch

> Both duration and pitch may range from 0 to 255.  Duration is in units of one hundredth of a second.  
> The value of pitch is obtained by taking the value you would use in a BASIC BEEP command, adding 60 
> then dividing by 2.