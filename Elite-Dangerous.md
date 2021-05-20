Elite Dangerous itself works fine on Linux, the Launcher is a little more problematic though. It crashes...
 * on launch
 * when selecting a game
 * when launching a game
 * when it feels like it

These crashes get more frequent after installing DXVK for... reasons.

Thus, we'd recommed to skip the launcher. This can be done by adding
```ini
[9c203b6ed35846e8a4a9ff1e314f6593]
start_params = /autorun /ed /autoquit
```
to your Legendary config file. `/ed` can be substituted with `/edh` (to launch ED: Horizons) or `/eda` (to launch ED: Arena).