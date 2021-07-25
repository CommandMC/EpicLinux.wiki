**Testers needed:** GTA V on Linux is... _fun_. These workarounds will probably constantly change, and the only way to verify them is to try them out! So please do so if you have the time

GTA V requires the use of [GloriousEggroll's version of Wine included in Proton-GE, specifically Proton-6.9-GE-1](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/6.9-GE-1) (6.10 doesn't work) (download and extract to anywhere, you'll need it later) instead of the default Wine/Lutris Wine. Installing [DXVK](https://github.com/doitsujin/dxvk/releases/latest) (also download and extract) is also **_very much_** recommended, as otherwise the game will, frankly, run and look like dogshit.

To start, create your Wineprefix directory (any directory, anywhere, just gotta know where it is) and open up a Terminal **inside it**. Run `export WINEPREFIX=$PWD` to set your Wine prefix to the current directory, then run `/path/to/Proton-6.9-GE-1/files/bin/wineboot -i && /path/to/Proton-6.9-GE-1/files/bin/wineserver --wait` to initialize the Prefix & wait for init to finish. Next, open up your Legendary config file (by default at `/home/$USER/.config/legendary/config.ini`). Add the following (replacing the paths to Proton-GE and your prefix location):
```ini
[9d2d0eb64d5c44529cece33fe2a46482]
wine_executable = /path/to/Proton-6.9-GE-1/files/bin/wine64

[9d2d0eb64d5c44529cece33fe2a46482.env]
WINEPREFIX = /path/to/prefix
```
In the same Terminal you ran the `export WINEPREFIX=$PWD` command in, now run `/path/to/dxvk-1.9/setup_dxvk.sh install` to install DXVK into that Wineprefix (again replacing the path with your own).

And now, you can actually launch the game (run `legendary launch 9d2d0eb64d5c44529cece33fe2a46482` now). A Rockstar Games Launcher install window will pop up, please select your desired language there and click continue a few times after that. Once the Launcher finishes installing, you will get a "Unable to launch game, please verify your game data" message. **This is normal behavior**, just click "Ok" and launch the game again.  
Once you launch it now, you'll get a login screen. Log in to your Rockstar Account, say no to the "Scanning for already installed games" message and close the launcher once you're on the game list (since it'll not detect that the game is on your account the first time it's launched). Then, launch the game one more time and it should just start.