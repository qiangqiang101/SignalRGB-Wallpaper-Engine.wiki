### <code>2.0+</code> I applied SignalRGB Lively Wallpaper in Lively Wallpaper, but nothing appeared.
On Windows 11 24H2+, this issue usually happens because WPF detects it is a "child" of a background process and aggressively pauses the CompositionTarget.Rendering loop to save power. according to Gemini. An issue have been reported to Lively Wallpaper github. Alternatively, use Wallpaper Engine.

### <code>2.0+</code> I applied SignalRGB Wallpaper Engine in Wallpaper Engine, but nothing appeared.
If you are on Windows 23H2 or older, update windows. Alternatetively, use Lively Wallpaper.

### On system startup, showing only a tiny window
Open up Wallpaper Engine Settings, General, Automatic Startup, Start with Windows, click Remove high priority.

![image](https://github.com/user-attachments/assets/0fcad62f-c72f-49e7-9018-52a63f9745dc)

## Fixed Issues
### Wallpaper doesn't react with SignalRGB
Open up Wallpaper Engine Settings, General, Windows, Monitor Identification, Choose either "Device path", "Managed" or "Layout".

![image](https://github.com/user-attachments/assets/4e1b92e3-6a59-4423-927c-8afe582d244c)

This issue has been resolved in version 1.1.

### Wallpaper cover image not update immediately
The settings will update every 5 seconds after you click OK, you can switch to another wallpaper and back to do a instant reload.
This issue has been resolved in version 1.1.

### Dark spots on screen
![image](https://github.com/user-attachments/assets/d7965b19-d83d-4834-80e6-ce64b4ae3106)
This issue has been resolved in version 1.0.

### SignalRGB kept crashing and restarting in a loop
This issue has been resolved in version 1.0.