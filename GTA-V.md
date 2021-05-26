**Testers needed:** GTA V on Linux is... _fun_. These workarounds will probably constantly change, and the only way to verify them is to try them out! So please do so if you have the time

GTA V requires the use of [Lutris' version of Wine](https://github.com/lutris/wine/releases/latest) (download and extract to anywhere, you'll need it later) instead of the default one. Installing [DXVK](https://github.com/doitsujin/dxvk/releases/latest) is also **_very much_** recommended, as otherwise the game will, frankly, run and look like dogshit (also download and extract). Using a virtual desktop is also recommended at first, to avoid the resolution changes the game does when ran for the first time

Alright, let's do this.  
To start, create your Wineprefix directory (any directory, anywhere, just gotta know where it is) and open up a Terminal inside it. Run `export WINEPREFIX=$PWD` to set your Wine prefix, then run `/path/to/lutris-6.1-3-x86_64/bin/wineboot -i` (substituting the path there of course) to actually create a new Wine prefix inside the specified folder. Remember to wait a bit after the "Please wait..." message disappears (10-15 seconds) to make sure all background processes quit.

Next, open up your Legendary config file. By default, it's at `/home/$USER/.config/legendary/config.ini`. Add the following (again replacing the paths to Lutris' Wine and your prefix location):
```ini
[9d2d0eb64d5c44529cece33fe2a46482]
wine_executable = /path/to/lutris-6.1-3-x86_64/bin/wine64

[9d2d0eb64d5c44529cece33fe2a46482.env]
WINEPREFIX = /path/to/prefix
```
Almost there now.  
In the same Terminal you ran the `export WINEPREFIX=$PWD` command in, now run `PATH=/path/to/lutris-6.1-3-x86_64/bin:$PATH /path/to/dxvk-1.8.1/setup_dxvk.sh install`. It's important that you don't miss the : or $ after the path to your Lutris' Wine folder, and of course replace the paths again.

Lastly (and you can skip this step if you're tired of this, but I'd really recommend not to), enable Wine's Virtual Desktop.  
On my installation, after launching the game, it set my monitors resolution to 800 x 600 and re-arranged my monitors so one was on top of the other. To prevent that junk, run `/path/to/lutris-6.1-3-x86_64/bin/winecfg`. Head over to the "Graphics" tab and enable "Emulate a virtual desktop". Set the virtual desktop size to be your monitors resolution for a full-screen experience, or any size you want.

And now, you can finally launch the game (run `legendary launch 9d2d0eb64d5c44529cece33fe2a46482` now). A Rockstar Games Launcher install window will pop up, please select your desired language there and click continue a few times after that. Once the Launcher finishes installing, you will get a "Unable to launch game, please verify your game data" message. **This is normal behavior**, just click "Ok", launch the game again and it _should_ work.

One last note: If you get a login screen on the Rockstar Games Launcher: Login, close the launcher once you're on the game list, and start the game again.