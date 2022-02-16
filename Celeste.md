Celeste requires a simple start parameter / environment variable set, since the default graphics driver (D3D11) does not work properly.  
Add **one** of the following code snippets to your Legendary config file:
```ini
[Salt]
start_params = /gldevice:OpenGL
```
**or**
```ini
[Salt.env]
FNA3D_FORCE_DRIVER = OpenGL
```
Additionally, you can also use `Vulkan` instead of `OpenGL` if your GPU supports it