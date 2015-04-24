FNA will check for certain environment variables to perform certain tasks in a non-default manner. For the most part these are meant to be used by both developers and customers, but there are also cases where we use environment variables as a means of working around a specific problem without requiring a build-time option/configuration.

### FNA_AUDIO_DEVICE_NAME
This is an environment variable that can be used to select an audio device other than the default as determined by FNA's sound backend. For example, this name might be something like "SB X-Fi Analog Stereo" for OpenAL Soft on Linux. Simply set this variable to the appropriate device name before running/initializing the game and FNA will use that device for audio contexts.

### FNA_WORKAROUND_WINDOW_RESIZABLE
SDL2 does not provide a means of enabling/disabling window resizability after the window has been created, so we check for this variable before window creation to determine whether or not to create the window with the SDL_WINDOW_RESIZABLE flag. Note that this still does not allow toggling AllowUserResizing!

To make your FNA window resizable, simply add this line before initializing your Game:

`Environment.SetEnvironmentVariable("FNA_WORKAROUND_WINDOW_RESIZABLE", "1");`