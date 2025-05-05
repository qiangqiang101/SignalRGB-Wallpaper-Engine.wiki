### On system startup, showing only a tiny window
Open up Wallpaper Engine Settings, General, Automatic Startup, Start with Windows, click Remove high priority.

![image](https://github.com/user-attachments/assets/0fcad62f-c72f-49e7-9018-52a63f9745dc)

### Wallpaper doesn't react with SignalRGB
Open up Wallpaper Engine Settings, General, Windows, Monitor Identification, Choose either "Device path", "Managed" or "Layout".

![image](https://github.com/user-attachments/assets/4e1b92e3-6a59-4423-927c-8afe582d244c)

### Wallpaper settings not update immediately
The settings will update every 5 seconds after you click OK, you can switch to another wallpaper and back to do a instant reload.

### Dark spots on screen
![image](https://github.com/user-attachments/assets/d7965b19-d83d-4834-80e6-ce64b4ae3106)
This issue I can't figure out how to fix yet.

### SignalRGB kept crashing and restarting in a loop
Press Win+R Open `regedit`, navigate to `Computer\HKEY_CURRENT_USER\Software\WhirlwindFX\SignalRgb\addons\e8875aa08a4c881f6c47c1b656125969`,change  enabled to false (credits to DDoS)
or run this [file](https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/raw/refs/heads/main/Disable-SRGB-Wallpaper.reg) (credits to Naitoshedo)