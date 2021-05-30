## This is a WIP Wiki entry explaining everything about Wine. Yes, everything

### What is Wine?
Wine translates (=/= emulates) Windows system calls to Linux ones, making Windows programs run on Linux. Over the years, it has matured quite a bit, with the only real incompatibilities now being Anticheat software and some day-one games

### How do I use Wine?
The easiest way to use Wine is to launch it using your Terminal. `wine WindowsProgram.exe` is enough to run a Windows program, but you might not want to do that straight away because...

### Wine Prefixes?
A Wine prefix (or Wine Bottle) essentially contains a virtual Windows filesystem. The default Wine prefix is located at `~/.wine`. Every program you use/install will see this folder (or, more specifically, the `drive_c` subfolder) as their C: drive, and will have access to every other program installed in that Prefix.

Now, you can set your Wine prefix location by setting the `WINEPREFIX` environment variable to any existing folder (using `export WINEPREFIX=/path/to/folder` on the Terminal for example). Afterwards, run `wineboot --init` (or just `wineboot -i` for short) to create a new prefix in that directory. A window saying something along the lines of `The Wine configuration in /path/to/folder is being updated, please wait…` will pop up. Wait until that window closes **+ another 15-20 seconds** (just to make sure every Wine process quits), and ta-da, your Wine prefix is ready.

### Using different Wine Prefixes
Once you have created a prefix using the procedure described above, you can use it by simple setting `WINEPREFIX` to that directory again. Running any program using Wine will now run it inside that prefix. This is useful for games with requirements like .NET or VCRuntime, as installing those on the default prefix might in turn break other games.