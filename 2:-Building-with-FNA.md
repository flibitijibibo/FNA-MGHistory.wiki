This is a guide to getting your game running on FNA.

Note that this entire guide can be done on Windows - you do not need a Mac or a Linux box to perform anything described on this page.

Also note that this is NOT strictly a guide on having your game fully ported to non-XNA platforms! FNA can only make XNA itself portable; whether or not your game is in any way portable is out of our hands. If this is a concern, look at "[FNA and Windows API](https://github.com/flibitijibibo/FNA/wiki/4:-FNA-and-Windows-API)".

### Making the FNA Solution
We strongly recommend making a brand new solution for the FNA version. It's possible to fiddle with your XNA solution to link your code against FNA, but it's probably just easier to make `YourGame.FNA.sln` and keep `YourGame.sln` as it is.

One thing you will NOT need to recreate is the content projects. When deploying to FNA, your content should already be complete and built. You can keep this in your solution if you like, but you will need to reference the XNA content pipeline here. You should not reference FNA in content projects!

Once you've remade your solution with all of your game's subprojects, add FNA.csproj into your solution. FNA, despite using many different C# wrappers, is just a single project file. This simplifies project generation and quickly gives you access to, for example, SDL2# if you need it in your game code.

Your projects' references are going to be the same as they were in XNA4, except now you will reference FNA instead of the XNA libraries.

Once all of the projects have been made and are linking to FNA, your solution should now compile. Simple as that!

### Recompiling the Shaders
Currently FNA depends on the MGFX format for OpenGL-compatible Effect shaders. This is inherited from the MonoGame project - we've made no changes to this subsystem, but we do intend to replace it at some point.

To compile your shaders, compile 2MGFX, which you can find in the FNA repository under `Tools/2MGFX/`. The output should be a `2MGFX.exe`, which is a console application that will rebuild your shaders.

With the command prompt, `cd` to the location of 2MGFX.exe, and run the program. It should give you the instructions you need to compile your .fx files into .fxg files, which is what FNA will read as Effect binaries.

There are currently a lot of problems with this format, so if you find that the shaders are busted, get in touch and we can try and figure out a workaround.

This will soon be replaced by MojoShader#, which will be able to interpret your original XNB-packed compiled shaders as they ship on Windows without the need to recompile. If you're interested in getting this out ASAP, please refer to this issue:

https://github.com/flibitijibibo/FNA/issues/247

### Rebuilding WMA/WMV Files
XNA uses Windows Media Player for the `Song` and the `VideoPlayer` implementations. Obviously we cannot use this in a multiplatform reimplementation, so currently we do not support WMA/WMV files. Instead, we support [Ogg Vorbis](http://www.vorbis.com/) for audio and [Ogg Theora](http://www.theora.org/) for video.

### Running the FNA Output
Once the FNA version has been built, copy over your Content folder and native libraries (which you should have downloaded along with FNA itself) into the output folder. From there, the game should be able to run!

This exact output will be what you run on Linux and Mac OS X. The only difference will be the native libraries in addition to `FNA.dll.config`, which should be in your output folder even if you're on Windows. `FNA.dll.config` is what remaps the native DLL names to the proper names of the native libraries on non-Windows operating systems. Aside from this, everything else should work - the C# assemblies, the Content, everything. Push this output to a Linux/OSX box and try them out!