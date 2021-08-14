Celeste requires d3dcompiler_47 and [DXVK](https://github.com/CommandMC/EpicLinux/wiki/Fixes-for-common-issues-and-Recommendations#2-install-dxvk) to be installed.

### d3dcompiler_47
The easiest way to install d3dcompiler_47 is to run the following commands after installing DXVK (modify the first command to point to your Wineprefix):
```sh
export WINEPREFIX=/path/to/wineprefix/here/

# Download d3dcompiler dlls
curl -L https://github.com/CommandMC/EpicLinux/raw/main/d3dcompiler.zip -o d3dcompiler.zip
# Unzip the file and put the dlls into the right location
unzip -o d3dcompiler.zip -d $WINEPREFIX/drive_c/windows
# Delete the zip file since we don't need it anymore
rm d3dcompiler.zip
```