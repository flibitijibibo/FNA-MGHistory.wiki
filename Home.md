### What is FNA?
FNA is a reimplementation of the Microsoft XNA Game Studio 4.0 Refresh libraries.

FNA is primarily developed by video game porter [Ethan Lee](http://www.flibitijibibo.com/), who has shipped more than a dozen ports of XNA games using the exact branch that you see on GitHub today!

Our goal is to preserve the XNA game library by reimplementing XNA itself, with an incredible focus on accuracy. We want to reproduce XNA as it was made my Microsoft, while providing an experience that feels "at home" on all of our target platforms. We don't use game-specific hacks in our code; either we do it right or we don't do it at all.

Because our platform focus is exclusively on fully open platforms, our primary focus is on the desktop. We support Windows, Mac, and GNU/Linux with a single assembly file. We don't use preprocessor conditionals for platforms; our platform model requires that we build a library that works on any platform, regardless of where it was built. When you build an FNA title with Visual Studio, you can expect it to function on Windows, Mac, and Linux with that one set of output assemblies.

We also strictly use Free Open Source Software in FNA. The FNA project will not act as a gateway into proprietary products; you should be able to freely do what you wish with our software and the software that we use to provide what we believe is an incredibly important project in preserving XNA and the games that were built with them. While it is certainly possible to use FNA to target closed platforms and technologies, we do not want to impose those restrictions on our development process (and consequently, _your_ development process!).


For more information, see the table of contents on the right.

### Customer Documentation
Documentation for customers running FNA games can currently be found on the PCGamingWiki:

http://pcgamingwiki.com/wiki/Engine:FNA

***

### Docs Coming Soon

In the meantime, read this tutorial by Michael Hicks:

http://www.gamasutra.com/blogs/MichaelHicks/20140623/219612/Converting_an_XNA4_Game_to_FNA.php

FNA 1.0's changes will steamroll over just about everything we could possibly document for beginners, so they will not be available until that time.

### Using the FNA GameWindow in System.Windows.Forms

For an example on how to use FNA's `GameWindow.Handle` IntPtr for System.Windows.Forms, see this example:

https://gist.github.com/flibitijibibo/cf282bfccc1eaeb47550

Note that you want the window to be borderless when attaching to a Panel. To do this, you can use the `GameWindow.IsBorderlessEXT` extension to remove the border.


### Roadmap

This is what's left before FNA 1.0:

https://github.com/flibitijibibo/MonoGame/issues?state=open

There are also some larger tasks, but flibit intends to do this on his own, as part of a larger XNA port (or ports?):

http://www.flibitijibibo.com/flibitTODO.txt

If you would like to tackle one of those tasks, contact him directly.
