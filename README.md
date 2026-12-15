# gta6-ugc-mp releases

Builds of the gta6-ugc-mp launcher for Windows. The source isn't here.

**[Download the launcher](https://github.com/meta-hub/gta6-ugc-mp-releases/releases/latest/download/ugc-launcher-setup.exe)**

1. Run the installer. It isn't signed with a Windows certificate yet, so
   SmartScreen may warn: choose *More info*, then *Run anyway*.
2. The launcher opens by itself and downloads the in-game UI, about 190 MB.
   That happens once.
3. Pick *Connect to IP* and type the address your host gave you.

After that the launcher updates itself when it starts and before it joins a
server.

You need your own copy of the game and an installed VODKA. Neither is included
here.

Releases named `ui-runtime-…` are the in-game UI's files. The launcher fetches
them; there is nothing to install from them by hand.

Includes [ViceHook](https://github.com/0x000NULL/vicehook) (MIT),
[CEF](https://github.com/chromiumembedded/cef) and
[CefSharp](https://github.com/cefsharp/CefSharp) (BSD-3-Clause) and .NET (MIT).
