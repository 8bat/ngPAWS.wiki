**BLOCK "string" picno procno**

Shows a layer that covers the game screen and draws the picture picno, then writes the text "string" below and waits for a keypress. When key is pressed proces procno is called.

If procno is zero, then nothing is called and nothing happens when a key is pressed (the game is blocked forever except some hyperlink in "string" prevents it.

See also:

* [SOFTBLOCK](SOFTBLOCK)