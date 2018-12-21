## Table of contents
- [Running the troubleshooter](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting/_edit#running-the-troubleshooter)
- [Could not find the game launcher](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#could-not-find-the-game-launcher)
- [The launcher crashes when I press Download and Play](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#the-launcher-crashes-when-i-press-download-and-play)
- [Clearing the launcher UI data](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#clearing-the-launcher-ui-data)
- [Graphics performance issues (software rendering)](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#graphics-performance-issues-software-rendering)
- [MSA daemon could not be found](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#msa-daemon-could-not-be-found)
- [No audio in the game launcher](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#no-audio)
- [Updating the launcher](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#updating-the-launcher)
- [1.8 does not work and crashes with `failed to locate madvise`](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#18-does-not-work-and-crashes-with-failed-to-locate-madvise)
- [Obtaining the game log](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#obtaining-the-game-log)
- [File picking doesn't work or crashes](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#file-picking-doesnt-work-or-crashes)

## Running the troubleshooter
Click the gear icon (settings) in the top right corner of the Qt launcher window, and press the [Run troubleshooter] button.

## Could not find the game launcher
This may happen when the game launcher has not been installed or set properly. The launcher (mcpelauncher-client) must be available in the PATH variable for the launcher to work.
If you are compiling from sources and do not want to install the launcher, please set the GAME_LAUNCHER_PATH at compile time with cmake (eg. `cmake -DGAME_LAUNCHER_PATH=/home/paul/mcpelauncher/build/mcpelauncher-client ..`, make sure that this is the path to the directory containing the binary, and not the binary itself). Otherwise make sure the launcher is properly installed in your system.

## The launcher crashes when I press Download and Play
First of all, make sure a version name is displayed under the Download and Play button. If it's not, please wait some time and/or try restarting the launcher. A window asking you to accept Google Play TOS should appear first.

If the launcher still crashes, it's possible you are trying to download a beta version of the game. Make sure to register in the beta first at [https://play.google.com/apps/testing/com.mojang.minecraftpe](https://play.google.com/apps/testing/com.mojang.minecraftpe).

You must have purchased Minecraft on the account you're trying to use.

In some cases, you may need to [clear the launcher data](#clearing-the-launcher-ui-data).

## Clearing the launcher UI data

Run the following commands:
```
rm -rf ~/.config/Minecraft\ Linux\ Launcher
rm -rf ~/.local/share/Minecraft\ Linux\ Launcher
rm -rf ~/.cache/Minecraft\ Linux\ Launcher
```

## Obtaining the game log
In order to be able to view the game log, in the launcher press the gear in the top right corner and check the "Show log when starting the game" option. This will show a log and update it in realtime. You can copy it by pressing the icon in the top-right corner of the log window.
Additionally, the log will be shown if the game crashes.