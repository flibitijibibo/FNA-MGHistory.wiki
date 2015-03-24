This is a guide to getting your game running on FNA.

Note that this entire guide can be done on Windows - you do not need a Mac or a Linux box to perform anything described on this page.

Also note that this is NOT strictly a guide on having your game fully ported to non-XNA platforms! FNA can only make XNA itself portable; whether or not your game is in any way portable is out of our hands. If this is a concern, look at "[FNA and Windows API](https://github.com/flibitijibibo/FNA/wiki/4:-FNA-and-Windows-API)".

### Making the FNA Solution
We strongly recommend making a brand new solution for the FNA version. It's possible to fiddle with your XNA solution to link your code against FNA, but it's probably just easier to make `YourGame.FNA.sln` and keep `YourGame.sln` as it is.

One thing you will NOT need to recreate is the content projects. When deploying to FNA, your content should already be complete and built. You can keep this in your solution if you like, but you will need to reference the XNA content pipeline here. You should not reference FNA in content projects!

Once you've remade your solution with all of your game's subprojects, add FNA.csproj into your solution. FNA, despite using many different C# wrappers, is just a single project file. This simplifies project generation and quickly gives you access to, for example, SDL2# if you need it in your game code.

Your projects' references are going to be the same as they were in XNA4, except now you will reference FNA instead of the XNA libraries.

Once all of the projects have been made and are linking to FNA, your solution should now compile. Simple as that!

### About Effect Support
FNA uses MojoShader to parse and rebuild Effect shaders to non-D3D graphics APIs. This allows us to use the original XNB-packed Effects built by XNA and effect binaries built by the DirectX SDK's Effect compiler.

However, there are two compatibility concerns relating to OpenGL.

#### Half Pixel Offsets
FNA does not attempt to undo half-pixel offsets applied by the game or its shaders. If you don't know what this is, don't worry. If you do know what this is and have applied them in your engine, simply remove them from the FNA version of your game and it should visually match D3D without any problems.

#### Depth Clipping Accuracy
Direct3D's depth clipping function is `[0, 1]`, whereas OpenGL's default depth clipping function is `[-1, 1]`. While we attempt to use [ARB_clip_control](https://www.opengl.org/registry/specs/ARB/clip_control.txt) to fix this, you should NOT depend on this to work (especially since the function was only made core in OpenGL 4.5)! You can fix this by clipping depth values manually, and this can be done at the shader level.

Here's an example of how to do this:
```
// Thanks to FNA contributor Elisée for this example!
// https://github.com/flibitijibibo/FNA/issues/282#issuecomment-73160489

// Store the opposite of the transformed position Z component in the
// unused Z component of the vertex shader output's tex coords:
VertexShaderOutput VertexShaderFunction(VertexShaderInput input)
{
    VertexShaderOutput output;
    // ...
    output.TexCoord.z = -wvPosition.z;
}

// And then clip any pixel with a Z < 0 in the pixel shader:
float4 PixelShaderFunction(VertexShaderOutput input) : COLOR0
{
    // ...
    clip( input.TexCoord.z );
    // ...
    return color;
}
```

### Rebuilding WMA/WMV Files
XNA uses Windows Media Player for the `Song` and the `VideoPlayer` implementations. Obviously we cannot use this in a multiplatform reimplementation, so currently we do not support WMA/WMV files. Instead, we support [Ogg Vorbis](http://www.vorbis.com/) for audio and [Ogg Theora](http://www.theora.org/) for video.

### Window Icons
Typically a Windows application will use the embedded .ico image for both the window icon and the icon used in other parts of the OS, such as the taskbar. This actually turns out to be unusable on other platforms, so we instead use a separate bitmap file to set the process icon. For OSX you don't have to worry about this; the icns file that is discussed in the "Distributing" section will cover everything there. For Windows and Linux, simply place a bitmap file in the game's root directory. The bitmap's filename is the same string as the window title, minus the characters that are not allowed for filenames. At minimum we support BMP files, but if your game is using the SDL2_image dependency, you can use PNG files as well. In any case, the recommended image size is at least 512x512, as many desktops will use this icon for more than just the 16x16 image next to the window title.

### Running the FNA Output
Once the FNA version has been built, copy over your Content folder and native libraries (which you should have downloaded along with FNA itself) into the output folder. From there, the game should be able to run!

This exact output will be what you run on Linux and Mac OS X. The only difference will be the native libraries in addition to `FNA.dll.config`, which should be in your output folder even if you're on Windows. `FNA.dll.config` is what remaps the native DLL names to the proper names of the native libraries on non-Windows operating systems. Aside from this, everything else should work - the C# assemblies, the Content, everything. Push this output to a Linux/OSX box and try them out!