Some bulletpoints first:

* Original PAWS used only 5 characters per word for word recognition, while Superglus/ngPAWS use 10.

* Some old ZX Spectrum games ran out of messages, and programmer used system messages instead. PAW PC and Superglus added more system messages to the original ZX Spectrum PAWS, and now some old ZX Spectrum games are using for user purposes some system messages that are reserver in PAW PC, Superglus or ngPAWS.

* PAWS did not support as many object attributes as ngPAWS does, thus everything that affect the old attributes may be a cause of conflict. For instance, the way the flags 57 and 57 work now is different, so every access to those flags should be double-checked.

* Some condacts do nothing now as they make no sense in the web/ngpaws context, specially all that were directly related with screen control (PROTECT, SAVEAT, BACKAT) or colors (INK, PAPER, BORDER, etc.). Also there are some condacts that don't work cause other reasons (as ANYKEY) or have changed their parameters (BEEP).
