FNA, in rare cases, will provide extensions to the XNA 4.0 Refresh specification in order to simplify often-unportable tasks, provide feature parity with other projects such as the MonoGame project, and so on.

This is the full list of extensions found in FNA and how they should be used.

### IsBorderlessEXT
`public bool IsBorderlessEXT { get; set; }` is a new property for `GameWindow` that gives you the ability to show/hide the window border without having to perform direct interop on the `Handle` pointer.

To use the IsBorderlessEXT extension:
```
public void ApplyVideoSettings()
{
	graphicsDeviceManager.ApplyChanges();

	/* We recommend setting this after calling ApplyChanges! */
	game.Window.IsBorderlessEXT = wantsBorderless;
}
```

### GetGUIDEXT
`public static string GetGUIDEXT(PlayerIndex playerIndex)` is a new method for `GamePad` that allows you to get the hardware GUID for a given controller. Since GUIDs are organized differently depending on the OS, we have abstracted the GUID string into a shortened, unified format that is consistent across operating systems.

To use the GetGUIDEXT extension:
```
public void IsPS4Controller()
{
	/* Try to only do this once on initialization! It's slow! */
	return GamePad.GetGUIDEXT(index).Equals("4c05c405");
}
```

### SetLightBarEXT
`public static void SetLightBarEXT(PlayerIndex playerIndex, Color color)` is a new method for `GamePad` that allows you to set the color of the light bar on a DualShock 4 controller.

Currently this is only supported on Linux. The following guide can be used by customers to enable this feature for their controller:


To access this feature, simply allow write permission to the `brightness` files for the red/blue/green LEDs via `/sys/class/leds/`. For example:

```
cd /sys/class/leds/
chmod 777 0003:054C:05C4.0021:red/brightness
chmod 777 0003:054C:05C4.0021:green/brightness
chmod 777 0003:054C:05C4.0021:blue/brightness
```

Note that the folder noted above can change per instance, but the constant value is `054C:05C4`, the hardware ID for the DualShock 4. Also note that you will need root access to run the chmod operations.


To use the SetLightBarEXT extension:
```
public void UpdateLightBar()
{
	if (playerIsDead)
	{
		GamePad.SetLightBarEXT(index, Color.Red);
	}
	else
	{
		GamePad.SetLightBarEXT(index, Color.Green);
	}
}
```

### SetStringMarkerEXT
`public void SetStringMarker(string text)` is a new method for `GraphicsDevice` that abstracts access to functions like `glStringMarkerGREMEDY` and `D3DPERF_SetMarker`. It should only be accessed in a debug context, and like D3DPERF_SetMarker, you should account for when the function is not available at runtime.

To use the SetStringMarkerEXT extension:
```
private bool failed = false;
[Conditional("DEBUG")]
public void GraphicsDebugString(string text)
{
	if (failed)
	{
		return;
	}
	try
	{
		graphicsDevice.SetStringMarkerEXT(text);
	}
	catch
	{
		failed = true;
	}
}

public void DrawStuff()
{
	GraphicsDebugString("First set of polygons");
	graphicsDevice.DrawIndexedPrimitives(...);
	GraphicsDebugString("Second set of polygons");
	graphicsDevice.DrawIndexedPrimitives(...);
}
```

### GetKeyFromScancodeEXT
`public static Keys GetKeyFromScancodeEXT(Keys scancode)` is a new method for `Keyboard` that translates a `Keys` value, interpreted as a scancode, into the actual `Keys` value based on the current keyboard layout. For example, on an AZERTY keyboard, GetKeyFromScancode(Keys.Q) will return Keys.A.

To use the GetKeyFromScancodeEXT extension:
```
private Keys PlayerForward;
private Keys PlayerBackward;
private Keys PlayerStrafeLeft;
private Keys PlayerStrafeRight;
private Keys PlayerUse;
public void AssignDefaultKeys()
{
    // Typically you might just assign a Keys value directly. Not here!
    PlayerForward =     Keyboard.GetKeyFromScancodeEXT(Keys.W);
    PlayerBackward =    Keyboard.GetKeyFromScancodeEXT(Keys.S);
    PlayerStrafeLeft =  Keyboard.GetKeyFromScancodeEXT(Keys.A);
    PlayerStrafeRight = Keyboard.GetKeyFromScancodeEXT(Keys.D);
    PlayerUse =         Keyboard.GetKeyFromScancodeEXT(Keys.E);
}
```

### TextInputEXT
`public static class Microsoft.Xna.Framework.TextInputEXT` is a new class that partially abstracts text input event handling.

To use the TextInputEXT extension:
```
using Microsoft.Xna.Framework.Input;
using SDL2;

private void OnTextInput(char c)
{
	System.Console.WriteLine("TEXT ENTERED: " + c.ToString());
}

public void StartTextInput()
{
	TextInputEXT.TextInput += OnTextInput;
	SDL.SDL_StartTextInput();
}

public void StopTextInput()
{
	SDL.SDL_StopTextInput();
	TextInputEXT.TextInput -= OnTextInput;
}
```

In addition to standard text input, the TextInput event can push one of a series of symbols to represent various text input actions:

```
(char) 8 - Backspace
(char) 9 - Tab
(char) 13 - Enter
(char) 22 - Control+V (Paste operator)
```

### SubmitFloatBufferEXT
`public void SubmitFloatBufferEXT(float[] buffer)` is a new method for `DynamicSoundEffectInstance` that allows you to directly submit float samples to the source, without having to convert to signed 16-bit PCM data. Typically this is used to directly stream float samples that are often provided by default in audio decoders.

This function is used exactly as the official `SubmitBuffer` method is used in XNA.

### TextureDataFromStreamEXT
`public static void TextureDataFromStream(Stream stream, out int width, out int height, out byte[] pixels)` is a new method for Texture2D that functions similarly to `Texture2D.FromStream()`, except that it does not generate a Texture2D instance. This is a convenience function that will only decode the image data for you.