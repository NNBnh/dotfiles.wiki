`WIP`

<h1 align="center">Windows manager Utopia</h1>
<p align="center">My idea of the best windows manager</p>
<p align="center"><a href=""><img src=""></a></p>
<p align="center">Artwork by <a href=""></a></p>

## 💡 About
A cross-platform Windows manager using web technology:
- Support Linux, MacOS, Windows, Android, IOS, ...
- Theming via HTML, JavaScript and other web frameworks/tools.
- Maybe using Webkit like [Web Greeter for LightDM](https://github.com/antergos/web-greeter).

## 🗃️ Container
Stand alone [I3/Sway container](https://i3wm.org/docs/userguide.html#_changing_the_container_layout) like [Tabbed](https://tools.suckless.org/tabbed) that can be config via web technology:
- A container can contain nothings, one or more application windows:
  - A container is an application window, therefore containers can be inside another container:
  - We can emulate workspace and virtual screen with this system.
- Container can be any layout via [CSS layout](https://www.w3schools.com/css/css_website_layout.asp) e.g:
  - [Tabbed, splith/splitv, stacking](https://i3wm.org/docs/userguide.html#_changing_the_container_layout).
  - Float layout. `#TODO`
  - [Other layout from Awesome WM](https://awesomewm.org/doc/api/libraries/awful.layout.html).
- Container config with web technology so it can do:
  - Window decoration with title, icon, borders, rounded corners, gaps.
  - System informations or interactable buttons (e.g: close tab/window button) using script.
  - Maybe even blur...

## Other
- Emulate dash board/widget system like [EWW](https://github.com/elkowar/eww) with [Startpages](https://stpg.tk).
- Background with image, video

## 💌 Credits
Special thanks to:
- [**I3**](https://i3wm.org) by [Michael Stapelberg](https://github.com/stapelberg)
- [Tabbed](https://tools.suckless.org/tabbed) by [`suckless.org`](https://suckless.org)