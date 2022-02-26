Cris Tales requires mf-install

1. Download [the latest master](https://github.com/z0z0z/mf-install/archive/refs/heads/master.zip) and extract it
2. Open up a terminal and navigate to the extracted folder
3. Set your Wineprefix, e. g. with `export WINEPREFIX=/path/to/prefix` (ideally you'd want to use a separate prefix for this game)  
   Read [this](https://github.com/CommandMC/EpicLinux/wiki/Wine-(Prefix)-Management#wine-prefixes) if you don't know what this means
4. If you're using a custom Wine version, set your PATH as well
5. Run `./mf-install.sh`

Optionally, you can also [enable virtual desktop](https://github.com/CommandMC/EpicLinux/wiki/Fixes-for-common-issues-and-Recommendations#3-try-the-virtual-desktop-feature). This will stop the game from not accepting input after alt-tabbing out (pretty standard Unity bug)