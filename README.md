# THEL Models releases

Signed Windows releases of THEL Models, a small local tool for data modelling: entities,
attributes and relations, laid out on canvases, kept as plain JSON files on your own disk.
Nothing is sent anywhere; the program only asks this repository whether a newer release
exists.

This repository holds releases only. The source is kept elsewhere.

## Install

1. Download `THEL-Models-v<version>-win-x64.zip` from the latest release.
2. Unpack it into `%LOCALAPPDATA%\Programs\THEL Models`.
3. Start `THEL Models.exe`. Right-click its taskbar icon and choose "Pin to taskbar" to keep it there.

Needs Windows 10 or 11 with the .NET 10 Desktop Runtime and the Microsoft Edge WebView2
Runtime (part of Windows 11).

## Updates

The program checks this repository when it starts and every six hours, and offers a newer
release in a banner. It installs a release only when every file in it is validly signed:
`THEL Models.exe` and `thel-models.exe` by Normal A/S, `WebView2Loader.dll` by Microsoft.
