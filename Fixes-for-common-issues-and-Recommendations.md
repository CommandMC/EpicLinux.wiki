## Recommendations:
### 1. Use one Wine prefix for one game
This helps organize your changes/workarounds for each game, as installing something that fixes one game might break another

### 2. Install DXVK
While Wine's own Direct3D implementations are passable, they're not really that fast. DXVK translates Direct3D API calls to Vulkan for a smooth playing experience.

To install it, download the latest release from [here](https://github.com/doitsujin/dxvk/releases), set your WINEPREFIX environment variable and run `/path/to/dxvk-1.9/setup_dxvk.sh install`

### 3. Try the Virtual Desktop feature
Inside `winecfg` -> "Graphics", there's a feature to emulate a virtual desktop. This fixes a lot of issues related to alt-tabbing and games losing focus.

Tip: If you set the Virtual Desktop resolution to your monitor's native resolution, Wine will run in Fullscreen, meaning as long as your games are also Fullscreen, you won't even notice it's there!

![An image on what exact setting to enable/change](https://i.imgur.com/QYAMjpX.png)

## Contribute
Once you got something working and there isn't already a Wiki page for it, please post your steps on the Discord or in an issue here so we can add it to our database