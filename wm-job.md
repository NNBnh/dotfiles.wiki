<h1 align="center">Windows manager's jobs</h1>
<p align="center"><q>Do One Thing and Do It Well</q></p>
<p align="center"><img src="https://user-images.githubusercontent.com/43980777/134518773-1862d6a4-3dea-4af7-a3aa-71cc79b91c71.png"></p>

## 💡 About

This is an aggressive windows manager ruleset following the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) strictly.

## 🧩 Widgets

First, let's get this quickly out of the way: widgets (like [bar](https://en.wikipedia.org/wiki/Taskbar), [menu](https://en.wikipedia.org/wiki/Menu_(computing))) should never be build-in to the windows manager! If you are thinking about creating a wm, you should highly consider not developing them building to your wm because because there is already tools out there that handle these widgets far better ([EWW](https://github.com/elkowar/eww), [Conky](https://github.com/brndnmtthws/conky), [bars](https://wiki.archlinux.org/title/List_of_applications#Taskbars), [menus](https://wiki.archlinux.org/title/List_of_applications#Application_launchers)).

## ⚙️ configuration

Almost nothing should have it own config language:
- If it's just hold simple values, use [TOML](https://toml.io) or [YAML](https://yaml.org) so user can generate/utilize it with their custom script.
- If it's need scripting, create an API, library or a CLI tool so user can utilize it with their favorite programing language.

## ⌨️ Hotkeys

The same go for keyboard shortcuts, hotkey daemons exist! ([SXHKD](https://github.com/baskerville/sxhkd), [Kanata](https://github.com/jtroo/kanata), [KMonad](https://github.com/kmonad/kmonad)). The only exception are to config mouse buttons (with mod keys) to focus, move and resize windows...

## 🖼️ Wallpaper

WM should not _**go out of it's way**_ to handle wallpaper, leave it to the [wallpaper setters](https://wiki.archlinux.org/title/List_of_applications/Other#Wallpaper_setters).