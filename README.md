# THEL Models releases

> **THEL Models is now EDM - Eldrup Data Models.** New releases are published in
> [Tobbou/EDM-releases](https://github.com/Tobbou/EDM-releases); install from there. This
> repository is no longer updated. Its last release, 0.7.0, is EDM under the old file names,
> so an installed THEL Models updates itself to EDM and moves along: program, settings and
> Claude Code registration. Your models stay where they are.
>
> The rest of this page describes THEL Models up to 0.6.

Signed Windows releases of THEL Models, a small local tool for data modelling: entities,
attributes and relations, laid out on canvases, kept as plain JSON files on your own disk.
AI agents such as Claude Code can use it too, through its built-in MCP server. Nothing is
sent anywhere; the program only asks this repository whether a newer release exists.

This repository holds releases only. The source is kept elsewhere.

## Install

1. Download `THEL-Models-v<version>-setup.exe` from the
   [latest release](https://github.com/Tobbou/THEL-Models-releases/releases/latest).
2. Run it. Leave "Let Claude Code use THEL Models" ticked if you use Claude Code.

It installs for you only, in `%LOCALAPPDATA%\Programs\THEL Models`, adds itself to the
Start menu and to Windows Settings > Apps, and needs no administrator rights. To keep it on
the taskbar, right-click its taskbar icon and choose "Pin to taskbar".

Needs Windows 10 or 11, and nothing has to be installed first: .NET is inside the program
(since 0.4.3). The window uses the Microsoft Edge WebView2 Runtime, which is part of Windows
11; on Windows 10 Setup says so and offers the download if it is missing.

**Prefer a zip?** Each release also has `THEL-Models-v<version>-win-x64.zip` with the same
program. Unpack all of it, start `THEL Models.exe` and choose **Install**. This installs the
same way, without the entry under Apps.

## Use it from Claude Code

When connected (during the installation, or later with Help > Connect to Claude Code),
Claude Code can create, change, check and export data models, and show them to you in the
program window. Restart Claude Code once after connecting. It runs:

```
claude mcp add --scope user thel-models -- "%LOCALAPPDATA%\Programs\THEL Models\thel-models.exe" mcp
```

Any other MCP client can use the same command: `thel-models.exe` with the argument `mcp`.
An agent that only has a shell can run `thel-models.exe guide` for the full instructions.

## Updates

The program checks this repository when it starts and every six hours, and offers a newer
release in a banner. It installs a release only when every file in it is validly signed:
`THEL Models.exe` and `thel-models.exe` by Normal A/S, `WebView2Loader.dll` by Microsoft.

## Remove it

Installed with the setup: Windows Settings > Apps, THEL Models, Uninstall. That also removes
it from Claude Code. Installed from the zip: close the program, delete
`%LOCALAPPDATA%\Programs\THEL Models` and "THEL Models" in the Start menu, and run
`claude mcp remove --scope user thel-models` if it was connected. Your models stay where you
keep them either way.
