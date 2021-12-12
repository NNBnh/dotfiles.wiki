<h1 align="center">Windows manager Utopia</h1>
<p align="center">My idea of the best windows manager</p>
<p align="center"><img src="https://user-images.githubusercontent.com/43980777/134518773-1862d6a4-3dea-4af7-a3aa-71cc79b91c71.png"></p>

## 💡 About
A cross-platform windows manager using web technology:
- Support Linux, MacOS, Windows, Android, IOS, ...
- Theming via HTML, CSS, JS and other web frameworks/tools.
- Maybe using [Webkit](https://webkit.org) like [Web Greeter for LightDM](https://github.com/antergos/web-greeter).

## 🚧 Implement
To implement this we gonna use containers, it's like [Tabbed](https://tools.suckless.org/tabbed) or [a stand alone I3/Sway container](https://i3wm.org/docs/userguide.html#_changing_the_container_layout) that can be config via web technology:
- A container can contain nothings, one or more application windows:
  - A container is an application window, therefore containers can be inside another container:
  - We can emulate workspace and virtual screen with this system.
- Container can be display in any layout via [CSS layout](https://www.w3schools.com/css/css_website_layout.asp) e.g:
  - [Tabbed, splith/splitv, stacking](https://i3wm.org/docs/userguide.html#_changing_the_container_layout).
  - Float layout.
  - [Other layout from Awesome WM](https://awesomewm.org/doc/api/libraries/awful.layout.html).
- Container config with web technology so it can do:
  - Window decoration with title, icon, borders, rounded corners, gaps.
  - System informations or interactable buttons (e.g: close tab/window button) using script.
  - Maybe even blur with [CSS blur](https://www.w3schools.com/howto/howto_css_blurred_background.asp)...

## 👍 Benefits
- People can use the pre-existing powerfull web technology meaning:
  - Web developers can quickly make a rice without have to learn new things.
  - Ricer will learn practical technology.
- User can share there config on the web as demo just like [Web Greeter for LightDM](https://github.com/antergos/web-greeter) (e.g: [Aether](https://github.com/NoiSek/Aether) and [it's demo](https://noisek.github.io/Aether)).
- We can emulate dash board/bar/widget system like [EWW](https://github.com/elkowar/eww) similar to how we create a [Startpages](https://stpg.tk).
- Have wallpaper without the need of a [wallpaper setters](https://wiki.archlinux.org/title/List_of_applications/Other#Wallpaper_setters) or go out of the way to support it:
  - Like a website, a container can set it background.
  - Wallpaper can be an image, video or anythings which eliminate the need of [Xwinwrap](https://github.com/ujjwal96/xwinwrap).
- Bloat? Because this windows manager using web technology, maybe we can use it as a web browser too. If so it's not as bloat or even less bloat that using other wm with an always open browser.
  - Bonus: Most web browser can already support open local image, video, document or event directory. We can improve for these features by support plugins for them... make most media player and file manager obsolete.

## 💌 Credits
Special thanks to:
- [**I3**](https://i3wm.org) by [Michael Stapelberg](https://github.com/stapelberg)
- [**Tabbed**](https://tools.suckless.org/tabbed) by [`suckless.org`](https://suckless.org)
- [**Web Greeter for LightDM**](https://github.com/antergos/web-greeter) by [it's contributors](https://github.com/Antergos/web-greeter/graphs/contributors)

## 📢 Highlights
- [**WinBox.js**](https://nextapps-de.github.io/winbox) by [Nextapps GmbH](https://github.com/nextapps-de)

<p align="right"><a href="https://www.youtube.com/watch?v=idpOunnpKTo" title="Easter egg">🥚</a></p>