### Docs Coming Soon

In the meantime, read this tutorial by Michael Hicks:

http://www.gamasutra.com/blogs/MichaelHicks/20140623/219612/Converting_an_XNA4_Game_to_FNA.php

FNA 1.0's changes will steamroll over just about everything we could possibly document for beginners, so they will not be available until that time.

### Using the FNA GameWindow in System.Windows.Forms

For an example on how to use FNA's `GameWindow.Handle` IntPtr for System.Windows.Forms, see this example:

https://gist.github.com/flibitijibibo/cf282bfccc1eaeb47550

Note that you want the window to be borderless when attaching to a Panel. To do this, you can use the `GameWindow.IsBorderlessEXT` extension to remove the border. (Be sure to `ApplyChanges()` afterward!)

### User Documentation

Documentation for customers running FNA games can currently be found on the PCGamingWiki:

http://pcgamingwiki.com/wiki/Engine:FNA

### Roadmap

This is what's left before FNA 1.0:

https://github.com/flibitijibibo/MonoGame/issues?state=open

There are also some larger tasks, but flibit intends to do this on his own, as part of a larger XNA port (or ports?):

http://www.flibitijibibo.com/flibitTODO.txt

If you would like to tackle one of those tasks, contact him directly.
