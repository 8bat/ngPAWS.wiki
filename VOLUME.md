**VOLUME channelno value**

Sets volume for channel channelno. To set maximum volume set value to 65535, to mute channel set volume to 0. Any intermediate value will be a value between silence and maximum volume (i.e 37868 = 50% of maximum volume).

* Please note the volume will be affecting only the sound being played. 
* Also note that when you set the volume to 0 it doesn't mean that it's not being played, so condacts like [ISMUSIC ](ISMUSIC )or [ISSOUND](ISSOUND) will return succeed on that channel.



