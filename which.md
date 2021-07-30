<h1 align="center"><u>Wh</u>y <u>I</u> <u>Ch</u>oose</h1>
<p align="center"><i>Why ~ ?</i></p>
<p align="center"><img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/160/twitter/281/thinking-face_1f914.png"></p>

## About
People may ask:

> Why?

Here is a list of software that I have experience or knowledge of, what i choose and **why i choose**.
The lists have been sorted by most recommended to the least.

> NOTE:
>
> |Key|Description                  |
> |---|-----------------------------|
> |1  |Primary: main uses           |
> |2  |Secondary: backup, additional|

## Contents
- [About](#about)
- [Contents](#contents)
- [System](#system)
  - [Operating system](#operating-system)
  - [Desktop environment](#desktop-environments)
  - [Windows manager](#windows-manager)
  - [Font](#font)
  - [Color scheme](#color-scheme)
- [Applications](#applications)
  - [Terminal emulator](#terminal-emulator)
  - [Files manager](#files-manager)
  - [Image viewer](#image-viewer)
  - [Media player](#media-player)
  - [Web browser](#web-browser)
- [Productivity](#productivity)
  - [Text editor](#text-editor)
  - [Image editor](#image-editor)
  - [Motion graphics](#motion-graphics)
  - [Game engine](#game-engine)
- [Programing](#programing)
  - [Interactive shell](#interactive-shell)
  - [Programing language](#programing-language)
  - [Web framework](#web-framework)
  - [Web styling](#web-styling)
- [Utilities](#utilities)
  - [Terminal multiplexers](#terminal-multiplexers)
  - [Selector](#selector)
  - [System monitor](#system-monitor)
  - [Text banner generator](#text-banner-generator)

## System
### Operating system
> NOTE:
>
> |Packages and software|Description                                                                                                                                    |
> |---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
> |`*NIX`               |`CLI` and `TUI` tools for programer and *hackerman*                                                                                            |
> |Advance              |Extremely large amount of packager                                                                                                             |
> |Stable               |Self explain                                                                                                                                   |
> |Addition             |Package manager with some packages pre-added to the repository                                                                                 |
> |Legacy               |Old software that is no longer supported, it only works on the operating system where it was built                                             |
> |Games                |Self explain                                                                                                                                   |
> |Expensive            |Software that look nice and easy to use but expensive and has cheaper (even free) equivalent that do exactly the same on other operating system|

|Name|Conscience|Weight|Packages and software|Customizable|Description|
|-|-|-|-|-|-|
|[![Nix OS](https://img.shields.io/badge/nixos%20-%235277C3.svg?style=for-the-badge&logo=nixos&logoColor=FFFFFF)](https://nixos.org) 1|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Minimalism|`*NIX`, advance|Flexible|It has the 2nd largest package library (just behind Arch), it's like [Gentoo](https://www.gentoo.org) (meaning you have to wait for it to build everything) but after that, you will have a nice, clean system. Every time you rebuild the OS it will save a generation so if your system some how break you can alway roll back|
|[![Void Linux](https://img.shields.io/badge/void_linux%20-%23478061.svg?style=for-the-badge&logo=linux&logoColor=FFFFFF)](https://voidlinux.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Minimalism|`*NIX`, advance, stable|Flexible|Enter the void and get the best of everything, the package list is rich! It's may not as rich as Arch but it's easier to install (no more tinkering with AUR and break the whole system) and a bit more stable. The installation is hardcore but way easier than Arch and the system files manager is more organized similar to BSD|
|[![Arch Linux](https://img.shields.io/badge/arch_linux%20-%231793D1.svg?style=for-the-badge&logo=arch-linux&logoColor=FFFFFF)](https://www.archlinux.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Light|`*NIX`, advance|Flexible|I used to play with Arch BTW. An advanced distribution for an OS ricer. It has the largest number of packages due to [AUR](https://aur.archlinux.org), you don't have to install many packages manually but at the cost of breaking your system at any point|
|[![Debian](https://img.shields.io/badge/debian%20-%23A81D33.svg?style=for-the-badge&logo=debian&logoColor=FFFFFF)](https://www.debian.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Light|`*NIX`, most stable|Flexible|Very very stable but a bit lacking in software compared to Arch and Void. It's not that bad, you'll still find most of the stuff you want but it lacks a lot of cool packages for an OS ricer (you can still install it manually)|
|[![Manjaro](https://img.shields.io/badge/manjaro%20-%2335BF5C.svg?style=for-the-badge&logo=manjaro&logoColor=FFFFFF)](https://manjaro.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Bloat|`*NIX`, advance, addition|Flexible|Arch based distro a.k.a Arch for n00b, recommend over Debian (and Debian based distro) if you are a thinker|
|[![Ubuntu](https://img.shields.io/badge/ubuntu%20-%23E95420.svg?style=for-the-badge&logo=ubuntu&logoColor=FFFFFF)](https://ubuntu.com) [![Pop!_OS](https://img.shields.io/badge/pop!__os%20-%23FAA41A.svg?style=for-the-badge&logo=gnome&logoColor=FFFFFF)](https://pop.system76.com) [![Elementary OS](https://img.shields.io/badge/elementary_os%20-%2364BAFF.svg?style=for-the-badge&logo=elementary&logoColor=FFFFFF)](https://elementary.io) [![Deepin](https://img.shields.io/badge/deepin%20-%23007CFF.svg?style=for-the-badge&logo=deepin&logoColor=FFFFFF)](https://www.deepin.org)|Meh|Bloat|`*NIX`, most stable, addition|Flexible|Debian based distro a.k.a Debian for n00b, recommend if you are not a thinker|
|[![Windows](https://img.shields.io/badge/windows_9%20-%230078D6.svg?style=for-the-badge&logo=windows&logoColor=FFFFFF)](https://www.microsoft.com/en-gb/software-download/windows10) 2|Evil|Very bloat|Legacy, games|Limit|Windows 10 with [windows 10 Debloater](https://github.com/sycnex/windows10debloater). As an OS ricer and a dev, Windows has a lot of limitations, hard to customize, most `CLI` tool isn't as good and easy to use as it is with `*NIX` even with [`wsl`](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux). Still handy to have in some cases|
|[![Mac OS](https://img.shields.io/badge/mac_os%20-%23999999.svg?style=for-the-badge&logo=apple&logoColor=FFFFFF)](https://www.apple.com/macos)|Evil|Very bloat|`*NIX`, stable, expensive|Limit|Have the best default *out of the box* experience, you need a MacBook (which is expensive) or good luck try to [Hackintosh](https://community.hackintoshshop.com). Recommend if you are really not a thinker or you are an Apple fan|

### Desktop environment
|Name|Weight|Customizable|Description|
|-|-|-|-|
|[![WM Only](https://img.shields.io/badge/wm_only%20-%23000000.svg?style=for-the-badge&logo=microsoft&logoColor=FFFFFF)](https://wiki.archlinux.org/index.php/Window_manager) 1|Minimalism|Most advance|Using just windows manager is hard and take time to config and get used to, othe than that a windows manager can give you endless customizability freedom to build your lightning fast as workflow|
|[![KDE Plasma](https://img.shields.io/badge/kde%20-%231D99F3.svg?style=for-the-badge&logo=kde&logoColor=FFFFFF)](https://www.kde.org/plasma-desktop)|Normal|Semi advance|A [KDE](https://develop.kde.org/products/frameworks) base desktop environment, this is the most advanced and easy to customize desktop environment, it's perfect for new Linux user that looking to customizability because it can be rice to how ever you desire|
|[![Gnome](https://img.shields.io/badge/gnome%20-%234A86CF.svg?style=for-the-badge&logo=gnome&logoColor=FFFFFF)](www.gnome.org)|Normal|Normal|A [GTK](https://www.gtk.org) base desktop environment, it's very polished and consistent in design but it's very restrictive in terms of customization and you have to commit to it's workflow|
|[![Pantheon](https://img.shields.io/badge/pantheon%20-%2364BAFF.svg?style=for-the-badge&logo=elementary&logoColor=FFFFFF)](https://elementary.io)|Normal|Meh|An [Mac OS](https://www.apple.com/macos) looking desktop environment, it's very well designed|
|[![Deepin](https://img.shields.io/badge/deepin%20-%23007CFF.svg?style=for-the-badge&logo=deepin&logoColor=FFFFFF)](https://www.deepin.org/en/dde)|Normal|Meh|A modern desktop environment for people who addicted to blur-glossy-glass effect|
|[![XFCE](https://img.shields.io/badge/xfce%20-%232284F2.svg?style=for-the-badge&logo=xfce&logoColor=FFFFFF)](https://xfce.org) 2|Light|Advance|XFCE embodies the traditional [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) of modularity and re-usability, it is actually slower than KDE so it's not recommend to use it over KDE but to use as a backup desktop environment along side your window manager|

### Windows manager
> *The less addition (bar, menu, window decoration) the windows manager have, the lighter and better it is*
>
> *(this has been explained in [Windows manager's jobs](https://github.com/NNBnh/dots/wiki/wm)).*

|Name|[Structure](https://github.com/NNBnh/dots/wiki/structure)|[Bar](https://en.wikipedia.org/wiki/Taskbar)|[Menu](https://en.wikipedia.org/wiki/Menu_(computing))|[Window decoration](https://en.wikipedia.org/wiki/Window_(computing)#Window_decoration)|Difficulty|Config method|Description|
|-|-|-|-|-|-|-|-|
|[![Qtile](https://img.shields.io/badge/qtile%20-%233776AB.svg?style=for-the-badge&logo=quicktime&logoColor=FFFFFF)](http://www.qtile.org) 1|Tree|Yes|No|Border|Easy|[Python](https://www.python.org)|With [Plasma](https://github.com/numirias/qtile-plasma) it can be use tree-base tiling system like I3 and Sway but because Qtile is [Python-base](https://www.python.org), it's way more hackable|
|[![Sway](https://img.shields.io/badge/sway%20-%23FF4040.svg?style=for-the-badge&logo=gumtree&logoColor=FFFFFF)](http://swaywm.org) [![i3-gaps](https://img.shields.io/badge/i3--gaps%20-%232B7DBC.svg?style=for-the-badge&logo=wire&logoColor=FFFFFF)](https://github.com/Airblader/i3)|Tree|Yes|No|Tabsbar|Easy|[Plain text](https://en.wikipedia.org/wiki/Plain_text) and script|It's a bit more bloat (Bar include), other than that this is two of the best windows manager because it's using tree-base tiling system, this allows for more flexible layouts than the list-based approach used by other windows manager|
|[![HerbstluftWM](https://img.shields.io/badge/herbstluftwm%20-%238F5902.svg?style=for-the-badge&logo=analogue&logoColor=FFFFFF)](https://herbstluftwm.org)|Tree|No|No|Border|Normal|Script|A blend between I3 (Tree tiling structure) and Xmonad (dynamic)|
|[![BSPWM](https://img.shields.io/badge/bspwm%20-%232F2F2F.svg?style=for-the-badge&logo=tiktok&logoColor=FFFFFF)](https://github.com/baskerville/bspwm)|Binary tree|No|No|Border|Normal|Script|My first windows manager, very minimalistic but it's using **binary** tree tiling system which is confusing|
|[![SpectrWM](https://img.shields.io/badge/spectrwm%20-%23CD0000.svg?style=for-the-badge&logo=the-spriters-resource&logoColor=FFFFFF)](https://github.com/conformal/spectrwm)|Dynamic list|Yes|Yes|Border|Easy|[Plain text](https://en.wikipedia.org/wiki/Plain_text)|Xmonad but better|
|[![Xmonad](https://img.shields.io/badge/xmonad%20-%235D4F85.svg?style=for-the-badge&logo=haskell&logoColor=FFFFFF)](https://xmonad.org)|Dynamic list|Yes|Yes|Border|Easy|[Haskell](https://www.haskell.org)|A dynamic windows manager but lighter and way easier to config than Awesome WM|
|[![Awesome WM](https://img.shields.io/badge/awesomewm%20-%23535D6C.svg?style=for-the-badge&logo=awesomewm&logoColor=FFFFFF)](https://awesomewm.org)|Dynamic list|Yes|Yes|Advance|Hard|[Lua](https://www.lua.org)|It's have a powerful widget system that can be any UI elements from taskbar to menu, dashboard ,lockscreen..., its takes a lot of time to config and you have to learn [Awesome API](https://awesomewm.org/apidoc/index.html)|
|[![FVWM](https://img.shields.io/badge/fvwm%20-%23003C3C.svg?style=for-the-badge&logo=microsoft&logoColor=FFFFFF)](https://www.fvwm.org)|Stacking|Yes|Yes|Advance|Hard|[Plain text](https://en.wikipedia.org/wiki/Plain_text)|Awesome WM without widgets|
|[![Fluxbox](https://img.shields.io/badge/fluxbox%20-%23687859.svg?style=for-the-badge&logo=hack-the-box&logoColor=FFFFFF)](http://fluxbox.org)|Stacking|Yes|Yes|Tabsbar|Easy|[Init](https://en.wikipedia.org/wiki/Init)|Openbox but a bit more advance|
|[![Openbox](https://img.shields.io/badge/openbox%20-%23A7A66B.svg?style=for-the-badge&logo=hack-the-box&logoColor=FFFFFF)](http://openbox.org)|Stacking|Yes|Yes|Titlebar|Easy|[Plain text](https://en.wikipedia.org/wiki/Plain_text) and [`GUI`](https://wiki.archlinux.org/index.php/Openbox#GUI_configuration)|User friendly, it's window decoration isn't as good as other|
|[![DWM](https://img.shields.io/badge/dwm%20-%231177AA.svg?style=for-the-badge&logo=suckless&logoColor=FFFFFF)](http://dwm.suckless.org)|Dynamic list|Yes|No|Border|Normal|Batch, compile [C](https://www.iso.org/standard/74528.html)|It's follow [Suckless philosophy](https://suckless.org/philosophy), you have to compile DWM yourself to config which it's suck more, just use Awesome WM which it's *secretly* a fork of DWM|

### Font
|Name|Aesthetic|Ligatures|Description|
|-|-|-|-|
|[![Iosevka](https://img.shields.io/badge/iosevka%20-%2328C5F1.svg?style=for-the-badge&logo=adobe-fonts&logoColor=FFFFFF)](https://typeof.net/Iosevka) 1|Best, [customizable](https://github.com/be5invis/Iosevka#build-your-own-style)|Meh|Made by [Belleve](https://github.com/be5invis), *Iosevka Curly* is my favorite. You can add more ligatures with [Ligaturizer](https://github.com/ToxicFrog/Ligaturizer). Iosevka also have it pair with [Sarasa Gothic](https://github.com/be5invis/Sarasa-Gothic): "a CJK programming font based on Iosevka and Source Han Sans" for Chinese and Japanese support. Iosevka is [customizable](https://typeof.net/Iosevka/customizer) meaning you can create your own fonts with it, i've created and used my own Iosevka-base font call [Bmono](https://github.com/NNBnh/bmono)|
|[![JetBrains](https://img.shields.io/badge/jetBrains%20-%23167DFF.svg?style=for-the-badge&logo=adobe-fonts&logoColor=FFFFFF)](https://www.jetbrains.com/lp/mono)|Nice, clean|Good|JetBrains Mono from [JetBrains](https://www.jetbrains.com), a perfect blend between Iosevka (aesthetic) and FiraCode (ligatures)|
|[![FiraCode](https://img.shields.io/badge/firacode%20-%23162B46.svg?style=for-the-badge&logo=adobe-fonts&logoColor=FFFFFF)](https://github.com/tonsky/FiraCode)|Meh, clutter|Best|The base font ([Fira mono](https://mozilla.github.io/Fira)) is made by [Mozilla](https://www.mozilla.org), the ligatures variant (Fira code) is made by [Nikita Prokopov](https://github.com/tonsky), highly recommended if you are a coder and you only care about ligatures|

### Color scheme
> *I rank these color scheme only by it's color and not by it's availability because i use [Base16 theme architecture](http://www.chriskempson.com/projects/base16).*
>
> *Paid color schemes are not included.*

|Name|Temperature|Description|
|-|-|-|
|[![Base16](https://img.shields.io/badge/base16%20-%23F7CA88.svg?style=for-the-badge&logo=krita&logoColor=333333)](https://github.com/chriskempson/base16-default-schemes) 1|Both|The Base16 Default Schemes made by [Chris Kempson](https://github.com/chriskempson) (the author that previously made [Tomorrow color scheme](https://github.com/chriskempson/tomorrow-theme)), a surprisingly good color scheme, a great blend between Gruvbox (harmony) and One (vibrant)|
|[![One](https://img.shields.io/badge/one%20-%2361AFF0.svg?style=for-the-badge&logo=atom&logoColor=FFFFFF)](https://github.com/atom/atom/tree/master/packages/one-dark-syntax)|Cool|Originally came from [Atom](https://atom.io), the color vibrant like neon lights|
|[![Nord](https://img.shields.io/badge/nord%20-%235E81AC.svg?style=for-the-badge&logo=krita&logoColor=FFFFFF)](https://www.nordtheme.com)|Cool|Made by [Arctic Ice Studio](https://github.com/arcticicestudio): "An arctic, north-bluish color palette. Created for the clean and uncluttered design pattern to achieve a optimal focus and readability for code syntax highlighting and UI components." It's like Gruvbox if it's a cool color schemes|
|[![Gruvbox](https://img.shields.io/badge/gruvbox%20-%233C3836.svg?style=for-the-badge&logo=vim&logoColor=FFFFFF)](https://github.com/morhetz/gruvbox)|Warm|Made by [Pavel Pertsev](https://github.com/morhetz): "Designed as a bright theme with pastel 'retro groove' colors and light/dark mode switching in the way of solarized. The main focus when developing Gruvbox is to keep colors easily distinguishable, contrast enough and still pleasant for the eyes."|
|[![Material](https://img.shields.io/badge/material%20-%2389DDFF.svg?style=for-the-badge&logo=visual-studio-code&logoColor=333333)](https://material-theme.site)|Both|made by [Mattia Astorino](https://github.com/equinusocio), it was created using [Material Design](https://design.google), it's look very marketable, the hue are too bright for my own taste|
|[![Dracula](https://img.shields.io/badge/dracula%20-%23BD93f9.svg?style=for-the-badge&logo=visual-studio-code&logoColor=FFFFFF)](https://draculatheme.com)|Cool|Made by [Zeno Rocha](https://zenorocha.com), it's a purple-ly color scheme that look nice and *sweet* but too neon bright for my own taste, the story behind this color scheme is also very interesting|
|[![Srcery](https://img.shields.io/badge/srcery%20-%2398BC37.svg?style=for-the-badge&logo=vim&logoColor=FFFFFF)](https://srcery-colors.github.io)|Warm|Made by the [Srcery team](https://github.com/srcery-colors), an alternative to Gruvbox, with colors that pop out and more vibrant than Gruvbox|
|[![Solarized](https://img.shields.io/badge/solarized%20-%23528DA2.svg?style=for-the-badge&logo=krita&logoColor=FFFFFF)](https://ethanschoonover.com/solarized)|Both|Made by [Ethan Schoonover](https://ethanschoonover.com), he designed this colorscheme with both precise CIELAB lightness relationships and a refined set of hues based on fixed color wheel relationships. It has been tested extensively in real world use on color calibrated displays and in a variety of lighting conditions... and it available/pre-installed everywhere. But i never find it nice|
|[![Monokai](https://img.shields.io/badge/monokai%20-%23F92672.svg?style=for-the-badge&logo=sublime-text&logoColor=FFFFFF)](https://monokai.pro)|Warm|Made by [Monokai](https://monokai.nl), Monokai (not pro) is my first color scheme that i use, the background color is not dark enough, and the color scheme isn't fit well with the terminal|

## Applications
### Terminal emulator
|Name|[Ligatures](https://en.wikipedia.org/wiki/Ligature_(writing))|[XIM support](https://www.x.org/releases/X11R7.7/doc/libX11/XIM/xim.html)|Graphics rendering|Weight|Customizable|Description|
|-|-|-|-|-|-|-|
|[![ST](https://img.shields.io/badge/st%20-%231177AA.svg?style=for-the-badge&logo=suckless&logoColor=FFFFFF)](https://st.suckless.org) 1|[With patch](https://st.suckless.org/patches/ligatures)|Yes|[With patch](https://st.suckless.org/patches/w3m)|Very light|~~Hard~~ [Easy](https://github.com/NNBnh/superb-st#%EF%B8%8F-configuration)|It's follow [Suckless philosophy](https://suckless.org/philosophy), ~~you have to compile and add a bunch of patches to ST yourself to config which it's suck more~~, but with [ST-flexipatch](https://github.com/bakkeby/st-flexipatch) we are able to transform ST into a perfect terminal: [SuperB ST](https://github.com/NNBnh/superb-st)|
|[![Alacritty](https://img.shields.io/badge/alacritty%20-%23FBAC00.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://github.com/alacritty/alacritty)|[No](https://github.com/alacritty/alacritty/issues/50)|Yes|Yes|Semi light|Easy|"Alacritty is the fastest terminal emulator in existence", except some [bloated features](https://github.com/alacritty/alacritty/blob/master/docs/features.md) it's very minimalistic|
|[![Kitty](https://img.shields.io/badge/kitty%20-%23784421.svg?style=for-the-badge&logo=c%2B%2B&logoColor=FFFFFF)](https://sw.kovidgoyal.net/kitty)|[Meh](https://github.com/kovidgoyal/kitty/issues/297)|[No](https://github.com/kovidgoyal/kitty/issues/459#issuecomment-381344194)|[Yes](https://sw.kovidgoyal.net/kitty/graphics-protocol.html)|Bloat|Easy|It has everything i need but also has a lot of bloated features that conflict with a terminal multiplexer or other tool|
|[![URXVT](https://img.shields.io/badge/urxvt%20-%23A456BC.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://wiki.archlinux.org/index.php/rxvt-unicode)|No|Yes|Yes|Light|Meh|ST beat URXVT in almost every category|

### Files manager
|Name|UI|Weight|Description|
|-|-|-|-|
|[![CLI](https://img.shields.io/badge/cli%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](http://xahlee.info/linux/linux_common_commands.html) 1|`CLI`|Minimalism|Just using the `CLI` (command-line interfaces), `cd`/`ls` around might be clumsy at first but if you can get over it, `CLI` is the most powerful interface for file management because it can work with a large variety of command utilities and save you a ton of times|
|[![LF](https://img.shields.io/badge/lf%20-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=FFFFFF)](https://github.com/gokcehan/lf)|`TUI`|Light|Very customizable and follows the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy), You have to write the script for whatever functionality you want|
|[![Nemo](https://img.shields.io/badge/nemo%20-%2387CF3E.svg?style=for-the-badge&logo=linux-mint&logoColor=FFFFFF)](https://github.com/linuxmint/nemo)|`GUI` (Cinnamon)|Less meh|It has everything a backup files manager should have|
|[![XPLR](https://img.shields.io/badge/xplr%20-%23000000.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://github.com/sayanarijit/xplr)|`TUI`|Light|Although it's UI kind of overwhelming, it's extremely hackable and integrate well with other `cli` tools|
|[![NNN](https://img.shields.io/badge/nnn%20-%232E3436.svg?style=for-the-badge&logo=c&logoColor=FFFFFF)](https://github.com/jarun/nnn)|`TUI`|Bloat|Way faster and more customizble than Ranger with [too many features](https://github.com/jarun/nnn#features)|
|[![SHFM](https://img.shields.io/badge/shfm%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://github.com/dylanaraps/shfm)|`TUI`|Very light|Writen in [pure sh](https://github.com/dylanaraps/pure-sh-bible), not very customizable|
|[![FFF](https://img.shields.io/badge/fff%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://github.com/dylanaraps/fff)|`TUI`|Very light|Writen in [pure bash](https://github.com/dylanaraps/pure-bash-bible), not very customizable|
|[![Ranger](https://img.shields.io/badge/ranger%20-%23DF661C.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://github.com/ranger/ranger)|`TUI`|Bloat|Takes a lot of time to config and still dissatisfied|
|[![VIFM](https://img.shields.io/badge/vifm%20-%2300677A.svg?style=for-the-badge&logo=vim&logoColor=FFFFFF)](https://vifm.info/)|`TUI`|Bloat|Faster than Ranger but have an outdated design and again: takes a lot of time to config and still dissatisfied|
|[![Thunar](https://img.shields.io/badge/thunar%20-%232284F2.svg?style=for-the-badge&logo=xfce&logoColor=FFFFFF)](https://docs.xfce.org/xfce/thunar/start)|`GUI` (XFCE)|Meh|Not as clean and functional as Nemo, dosen't even have undo|

> 📢 **Honorable Mention**:
>
> |Name|UI|Weight|Description|
> |-|-|-|-|
> |[![Files](https://img.shields.io/badge/files%20-%23FFFFFF.svg?style=for-the-badge&logo=windows&logoColor=333333)](https://github.com/files-community/Files)|`GUI`|Meh|"An enthusiast take on what a modern file explorer should be", it's only run on Windows but it's a good alternative to *file explorer*|

### Image viewer
|Name|Weight|Customizable|Description|
|-|-|-|-|
|[![MPV](https://img.shields.io/badge/mpv%20-%23520053.svg?style=for-the-badge&logo=youtube&logoColor=FFFFFF)](https://mpv.io) 1|Less meh|Most advance|MPV is secretly a good image viewer. Use [MPV Image Viewer](https://github.com/occivink/mpv-image-viewer) to turn MPV into a perfect image viewer|
|[![IMV](https://img.shields.io/badge/imv%20-%23000000.svg?style=for-the-badge&logo=linux&logoColor=FFFFFF)](https://github.com/eXeC64/imv) |Light|Easy|Very customizable and minimalistic, it also supports Wayland natively|
|[![Qview](https://img.shields.io/badge/qview%20-%23E75D5B.svg?style=for-the-badge&logo=qt&logoColor=FFFFFF)](https://interversehq.com/qview)|Light|Meh|Minimum and clean like IMV but have little to no customizability, it's can also run on Windows|
|[![SXIV](https://img.shields.io/badge/sxiv%20-%23222222.svg?style=for-the-badge&logo=linux&logoColor=FFFFFF)](https://github.com/muennich/sxiv)|Light|Hard|It's follow [Suckless philosophy](https://suckless.org/philosophy), you have to compile SXIV yourself to config which it's suck more|
|[![FEH](https://img.shields.io/badge/feh%20-%23CA022E.svg?style=for-the-badge&logo=linux&logoColor=FFFFFF)](https://feh.finalrewind.org)|Meh|Meh|Meh|

> 📢 **Honorable Mention**:
>
> |Name|Weight|Customizable|Description|
> |-|-|-|-|
> |[![Image Glass](https://img.shields.io/badge/image_glass%20-%233C58AD.svg?style=for-the-badge&logo=windows&logoColor=FFFFFF)](https://imageglass.org)|Meh|Advance|It's only run on Windows but it's is the best image viewer for Windows, it's well design with enough feature to even do some light modification but not too bloat|

### Media player
|Name|Weight|Description|
|-|-|-|
|[![MPV](https://img.shields.io/badge/mpv%20-%23520053.svg?style=for-the-badge&logo=youtube&logoColor=FFFFFF)](https://mpv.io) 1|Light|It's play music and video, that is all i need|
|[![VLC](https://img.shields.io/badge/vlc%20-%23FF8800.svg?style=for-the-badge&logo=vlc-media-player&logoColor=FFFFFF)](https://www.videolan.org/vlc)|Bloat|Customizable and have a lot of features but the default clutter|

### Web browser
***Web browser*** + ***Document viewer*** + ***Office suite*** ([OnlyOffice](http://www.onlyoffice.com))

> *Remember to install [recommended privacy/security add-ons by Privacytools.io](https://www.privacytools.io/browsers/#addons)*
>
> *Also take a look at* [`/wg/ - /stpg/`](https://stpg.tk) *to create your own startpages*

|Name|Conscience|Customizable|Privacy|Privacy by default|Description|
|-|-|-|-|-|-|
|[![Firefox](https://img.shields.io/badge/firefox%20-%23FF7139.svg?style=for-the-badge&logo=firefox-browser&logoColor=FFFFFF)](https://www.mozilla.org/en-US/firefox/new) 1|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|[Easy](https://color.firefox.com) and [advance with `user-defined CSS`](https://www.reddit.com/r/firefox/wiki/userchrome)|[Best](https://www.privacytools.io/browsers)|Meh|It's the only not chromium based browser on this list, took a bit to configure, after that Firefox become perfection|
|[![UnGoogle Chromium](https://img.shields.io/badge/ungoogle_chromium%20-%234285F4.svg?style=for-the-badge&logo=google-chrome&logoColor=FFFFFF)](https://github.com/Eloston/ungoogled-chromium)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Meh|[Good](https://www.youtube.com/watch?v=mHHtAksRlNg)|Meh|"UnGoogle Chromium is Google Chromium, sans dependency on Google web services, features tweaks to enhance privacy, control, and transparency"|
|[![Brave](https://img.shields.io/badge/brave%20-%23FB542B.svg?style=for-the-badge&logo=brave&logoColor=FFFFFF)](https://brave.com)|Meh|Meh|Meh|Good|It's have the best default security, great for non tech-savvy user|
|[![Vivaldi](https://img.shields.io/badge/vivaldi%20-%23EF3939.svg?style=for-the-badge&logo=vivaldi&logoColor=FFFFFF)](https://vivaldi.com)|Meh|Good|Meh|Meh|It's have a ton of customizable options but it's still doesn't satisfy my need, i found [Firefox's `user-defined CSS`](https://www.reddit.com/r/firefox/wiki/userchrome) way more appealing|
|[![Chrome](https://img.shields.io/badge/chrome%20-%234285F4.svg?style=for-the-badge&logo=google-chrome&logoColor=FFFFFF)](https://www.google.com/chrome)|Evil|Meh|Bad|Bad|If you aren't rely too much on Google services (and you shouldn't), use anything but Chrome|

> 📢 **Honorable Mention**:
>
> |Name|Conscience|Customizable|Privacy|Privacy by default|Description|
> |-|-|-|-|-|-|
> |[![Cốc Cốc](https://img.shields.io/badge/cốc_cốc%20-%234FBA69.svg?style=for-the-badge&logo=c&logoColor=FFFFFF)](https://coccoc.com)|Meh|Meh|Meh|Meh|It's have a bunch of features aim for Vietnamese, most of them are bloated and can be achived via add-ons except one killer feature: The media downloader can detect media on any website and download it at any quality or format, this is way more powerfull than any video/audio downloader add-ons most work like crap, some time it can even out-shine [`youtube-dl`](https://youtube-dl.org) because [`youtube-dl`](https://youtube-dl.org) can't process every website but Cốc Cốc does|
> |[![Edge](https://img.shields.io/badge/edge%20-%230078D7.svg?style=for-the-badge&logo=microsoft-edge&logoColor=FFFFFF)](https://microsoftedgewelcome.microsoft.com)|Evil|Meh|Meh|Meh|It's come default with the Windows 10 installation so you don't need to install Chrome, that all|

## Productivity
### Text editor
|Name|Conscience|UI|Weight|Customizable|Description|
|-|-|-|-|-|-|
|[![Kakoune](https://img.shields.io/badge/kakoune%20-%23F9765A.svg?style=for-the-badge&logo=kodi&logoColor=FFFFFF)](https://kakoune.org) 1|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|`TUI`|Minimalism|Very easy|Have even better default and easier to config than Emacs and Neovim. It's build from the ground up with a [philosophy](http://kakoune.org/why-kakoune/why-kakoune.html) in mind, Kakoune is extremely minimalistic, flexible and have a potential to be the best `TUI` text editor if it's more popular|
|[![Neovim](https://img.shields.io/badge/neovim%20-%2357A143.svg?style=for-the-badge&logo=neovim&logoColor=FFFFFF)](https://neovim.io)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|`TUI` and [a lot of epic `GUI`](https://github.com/neovim/neovim/wiki/Related-projects#gui)|Light|Easy|Neovim > Vim: "Vim-fork focused on extensibility and usability", Have better default and easier to config than Emacs|
|[![Vim](https://img.shields.io/badge/vim%20-%23019733.svg?style=for-the-badge&logo=vim&logoColor=FFFFFF)](https://www.vim.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|`TUI` and [a shitty `GUI`](https://vimhelp.org/gui.txt.html)|Light|Easy|[*Neovim > Vim*](https://neovim.io/doc/user/nvim.html#nvim-from-vim)|
|[![Emacs](https://img.shields.io/badge/emacs%20-%237F5AB6.svg?style=for-the-badge&logo=gnu-emacs&logoColor=FFFFFF)](https://www.gnu.org/software/emacs)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|`GUI` and a shitty `TUI`|Bloat|Most advance|Extremely customizable but takes a lot of time to config and still dissatisfied|
|[![VScodium](https://img.shields.io/badge/vscodium%20-%23007ACC.svg?style=for-the-badge&logo=visual-studio-code&logoColor=FFFFFF)](https://vscodium.com)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) (tamed evil)|`GUI`|Bloat|Advance|"Free/Libre Open Source Software Binaries of VSCode", it's have the best [LPS](https://langserver.org) support|
|[![VScode](https://img.shields.io/badge/vscode%20-%23007ACC.svg?style=for-the-badge&logo=visual-studio-code&logoColor=FFFFFF)](https://code.visualstudio.com)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) (semi evil)|`GUI`|Bloat|Advance|[*VScodium > VScode*](https://vscodium.com/#why)|
|[![Atom](https://img.shields.io/badge/atom%20-%2366595C.svg?style=for-the-badge&logo=atom&logoColor=FFFFFF)](https://atom.io)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) (semi evil)|`GUI`|Meh|Semi advance|Booting up a bit slow, more customizable (but harder) than VScode and VScodium|
|[![Sublime](https://img.shields.io/badge/sublime%20-%23FF9800.svg?style=for-the-badge&logo=sublime-text&logoColor=FFFFFF)](https://www.sublimetext.com)|Meh|`GUI`|Meh|Meh|Booting up very fast, (often pop up asking you to buy license)|
|[![Notepad++](https://img.shields.io/badge/notepad++%20-%2390E59A.svg?style=for-the-badge&logo=notepad%2B%2B&logoColor=333333)](https://notepad-plus-plus.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|`GUI`|Light|Nope|A text editor that Windows should have by default, very lacking in features and customizable|

### Image editor
|Name|Conscience|Manipulate|Drawing|Pixel art|Description|
|-|-|-|-|-|-|
|[![GIMP](https://img.shields.io/badge/gimp%20-%235C5543.svg?style=for-the-badge&logo=gimp&logoColor=FFFFFF)](https://www.gimp.org) 1|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Good|Meh|Best|GIMP is perfect as an advanced pixel art drawing software (have more features than [Aseprite](https://www.aseprite.org) and less clutter than Krita). It's a pretty good image manipulation. GIMP is also using GTK so it looks good with my OS rice|
|[![Figma](https://img.shields.io/badge/figma%20-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=FFFFFF)](https://www.figma.com) 2|Meh||||Vector editor for web dev. Looking forward to [Akira](https://github.com/akiraux/Akira)|
|[![Krita](https://img.shields.io/badge/krita%20-%233BABFF.svg?style=for-the-badge&logo=krita&logoColor=FFFFFF)](https://krita.org)|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Meh|Best|Good|If someone asks me what drawing software they should use, i will recommend Krita. It is highly customizable/extensible. Krita focuses a lot on drawing but is not perfect for manipulating images|
|[![Pixlr](https://img.shields.io/badge/pixlr%20-%23166969.svg?style=for-the-badge&logo=canonical&logoColor=FFFFFF)](https://pixlr.com/e)|Meh|Good|Meh|Good|Image editor but it's a web app, this is my first image editor that i use (other than MS paint), it used to have fewer ads than the last time i check|
|[![Affinity Photo](https://img.shields.io/badge/affinity_photo%20-%237E4DD2.svg?style=for-the-badge&logo=affinity-photo&logoColor=FFFFFF)](https://affinity.serif.com/en-gb/photo)|Meh|Best|Meh|Good|Best alternative to Photoshop|
|[![Photoshop](https://img.shields.io/badge/photoshop%20-%2331A8FF.svg?style=for-the-badge&logo=adobe-photoshop&logoColor=FFFFFF)](https://alternativeto.net/software/adobe-photoshop)|Evil|Good|Meh|Good|I use (crack) Photoshop longer than any other image editor. It was heavy, laggy and crash all the time. Then i switched to Affinity Photo and my life got better|

### Motion graphics
[![Blender](https://img.shields.io/badge/blender%20-%23F5792A.svg?style=for-the-badge&logo=blender&logoColor=FFFFFF)](https://www.blender.org)

***Motion graphics*** + ***3D modeling*** + ***Video editor***
- Blender can create 3D motion graphics and 2D animation
- It's a great 3D modeling tool for creating game asset
- Can use as a hardcore video editor (Yes, i know what you're thinking)

### Game engine
|Name|Conscience|2D|3D|Weight|Description|
|-|-|-|-|-|-|
|[![Godot](https://img.shields.io/badge/godot%20-%23478CBF.svg?style=for-the-badge&logo=godot-engine&logoColor=FFFFFF)](https://godotengine.org) 1|[FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software)|Good|Semi meh|Very light|Godot is the fastest growing game engine. It is as powerful as GameMaker 2D (or even better) in making 2D game and threatens to beat Unity and Unreal in making 3D game. Godot is also free so give it a try first|
|[![GameMaker](https://img.shields.io/badge/gamemaker%20-%238CD248.svg?style=for-the-badge&logo=nintendo-gamecube&logoColor=FFFFFF)](https://www.yoyogames.com)|Meh|Good|Very meh|Light|GameMaker 2D is alright, just don't think about making a 3D game with it|
|[![Unreal Engine](https://img.shields.io/badge/unreal_engine%20-%23313131.svg?style=for-the-badge&logo=unreal-engine&logoColor=FFFFFF)](https://www.unrealengine.com)|Meh|Meh|Good|Bloat|A very good choice if you want to make a AAA-like 3D game|
|[![Unity](https://img.shields.io/badge/unity%20-%23000000.svg?style=for-the-badge&logo=unity&logoColor=FFFFFF)](https://unity.com)|Semi evil|Meh|Good|Bloat|It's the most popular game engine, you can find a lot of tutorials and asset ... you can make a shitty game without touching a single line of code (don't). The drawback is that Unity is very heavy and ten to crash, it also **doesn't have dark mode** if you use the free version|

## Programing
### Interactive shell
> *I rank these shells only by it's interactive usage and some light shell scripting.*
>
> *This list dosen't include specs comparison. For that, take a look at [Comparison of command shells](https://en.wikipedia.org/wiki/Comparison_of_command_shells)*

|Name|Description|
|-|-|
|[![Xonsh](https://img.shields.io/badge/xonsh%20-%233776AB.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://xon.sh)|Basically  [Python](https://www.python.org) (yes, the real interactive [Python](https://www.python.org)) with better shell integration, what make this (IMHO) better than Powershell is because [Python](https://www.python.org) is already a popular alternative to BASH in shell scripting and Xonsh come with [many interactive features](https://xon.sh/contents.html#comparison) which Powershell lacking|
|[![Elvish](https://img.shields.io/badge/elvish%20-%2355BB55.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://elv.sh)|This shell is like if Powershell's modern language features are combined with FISH's interactive features, it's built-in menu system is extremely powerful, it can become a tab completion selector, command/directory history searcher and even a files manager|
|[![FISH](https://img.shields.io/badge/fish%20-%23D01F30.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://fishshell.com)|It's the most popular non-`POSIX` shell, it's lived up to its name as a "friendly interactive shell" because it have many interactive features without requiring extensive configuration|
|[![Powershell](https://img.shields.io/badge/powershell%20-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=FFFFFF)](https://github.com/powershell/powershell)|Is it a shell with modern language features? Nah! More like a [C#](https://docs.microsoft.com/en-us/dotnet/csharp) variant with shell syntax, although [it's consistent and well design](http://xahlee.info/comp/why_i_love_powershell.html), it bundle with [`.NET`](https://dotnet.microsoft.com) integration bloatedness (which doesn't mean anything on Linux) and doesn't offer many interactive features compare to other shell|
|[![ZSH](https://img.shields.io/badge/zsh%20-%237ED1FF.svg?style=for-the-badge&logo=gnu-bash&logoColor=333333)](https://wiki.archlinux.org/index.php/Zsh)|Because it's (mostly) compatible with BASH, it's the most popular shell out there, it isn't offer many interactive features and most must be installed through plugins and took a lot of time to config and even then you will still feel unsatisfied|
|[![BASH](https://img.shields.io/badge/bash%20-%234EAA25.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://www.gnu.org/software/bash)|It's too old and barebone in term of interactive features, use anything else but it|

> 📢 **Honorable Mention**:
>
> |Name|Description|
> |-|-|
> |[![Nushell](https://img.shields.io/badge/nushell%20-%23389D70.svg?style=for-the-badge&logo=accenture&logoColor=FFFFFF)](https://www.nushell.sh)|It's an alternative to Powershell, still a `WIP` and unusable|

> *For more, take a look at [Alternative Shells](https://github.com/oilshell/oil/wiki/Alternative-Shells).*

### Programing language
> *This list dosen't include specs comparison. For that, take a look at [Comparison of programming languages](https://en.wikipedia.org/wiki/Comparison_of_programming_languages).*

|Name|Description|
|-|-|
|[![Rust](https://img.shields.io/badge/rust%20-%23000000.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://www.rust-lang.org) 1|"A language empowering everyone to build reliable and efficient software", it's might be difficult to learn but the products it make is blazingly fast, guarantee memory/thread-safety...|
|[![Go](https://img.shields.io/badge/go%20-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=FFFFFF)](https://golang.org)|For me, [*Rust > Go*](https://www.youtube.com/watch?v=ZJ6dVVobjaI)|
|[![Nim](https://img.shields.io/badge/nim%20-%23FFE953.svg?style=for-the-badge&logo=nim&logoColor=333333)](https://nim-lang.org)|Nim is easy/fun, fast and neat (Top 1 in [The best (productivity-enhancing, well-designed, and concise, rather than just popular or time-tested) programming languages](https://www.slant.co/topics/5984/~productivity-enhancing-well-designed-and-concise-rather-than-just-popular-or-time-tested-programming-lang)) But i already have Python as a easy/fun language, and for making big software i just use Rust|

### Scripting language

|Name|Description|
|-|-|
|[![Python](https://img.shields.io/badge/python%20-%233776AB.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://www.python.org) 1|Popular, easy and fun to write but a bit slow. Although it isn't as portable as shell script, it's still pre install on many big OS or come with many popular software. It's a great alternative to shell script|
|[![DASH](https://img.shields.io/badge/dash%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](http://gondor.apana.org.au/~herbert/dash) [![MRSH](https://img.shields.io/badge/mrsh%20-%233395FF.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://mrsh.sh)|Any [`POSIX` compliance](https://en.wikipedia.org/wiki/POSIX) shell that encouraging users write portable shell scripts, this mean the products can be easily install and run on any `*NIX` OS without much dependencies. The language is quite easy to write small `CLI` utilities but if the product has more than 80 lines of code it will be really frustrating to maintain, for that reason i now switch to Python (but but if you still want to write shell script i highly recommend you to use [shellharden](https://github.com/anordal/shellharden) or [shellcheck](https://github.com/koalaman/shellcheck))|
|[![Perl](https://img.shields.io/badge/perl%20-%2339457E.svg?style=for-the-badge&logo=perl&logoColor=FFFFFF)](https://www.perl.org)|Although it's better than BASH, Perl is less portable than BASH and have many [Criticism](https://en.wikipedia.org/wiki/Perl#Criticism)|
|[![BASH](https://img.shields.io/badge/bash%20-%234EAA25.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://www.gnu.org/software/bash)|Doesn't better much than DASH/MKSH and doesn't even that portable|

### Web development language

|Name|Description|
|-|-|
|[![TypeScript](https://img.shields.io/badge/typescript%20-%233178C6.svg?style=for-the-badge&logo=typescript&logoColor=FFFFFF)](https://www.typescriptlang.org) 1|"It is a strict syntactical superset of JavaScript and adds optional static typing to the language. TypeScript is designed for the development of large applications and transcompiles to JavaScript."|
|[![JavaScript](https://img.shields.io/badge/javascript%20-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=333333)](https://www.javascript.com)|[*TypeScript > JavaScript*](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)|

### Web framework
`#TODO`

|Name|Description|
|-|-|
|[![Svelte](https://img.shields.io/badge/svelte%20-%23FF3E00.svg?style=for-the-badge&logo=svelte&logoColor=FFFFFF)](https://svelte.dev)||
|[![Vue](https://img.shields.io/badge/vue%20-%234FC08D.svg?style=for-the-badge&logo=vue-dot-js&logoColor=FFFFFF)](https://vuejs.org)||
|[![React](https://img.shields.io/badge/react%20-%2361DAFB.svg?style=for-the-badge&logo=react&logoColor=000000)](https://reactjs.org)||
|[![Angular](https://img.shields.io/badge/angular%20-%23DD0031.svg?style=for-the-badge&logo=angular&logoColor=FFFFFF)](https://angular.io)||
|[![HTML](https://img.shields.io/badge/html%20-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=FFFFFF)](https://html.spec.whatwg.org)||

### Web styling
`#TODO`

|Name|Description|
|-|-|
|[![SASS](https://img.shields.io/badge/sass%20-%23CC6699.svg?style=for-the-badge&logo=sass&logoColor=FFFFFF)](https://sass-lang.com)||
|[![Less](https://img.shields.io/badge/less%20-%231D365D.svg?style=for-the-badge&logo=less&logoColor=FFFFFF)](https://lesscss.org)||
|[![Tailwindcss](https://img.shields.io/badge/tailwindcss%20-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=FFFFFF)](https://tailwindcss.com)||
|[![Bootstrap](https://img.shields.io/badge/bootstrap%20-%237952B3.svg?style=for-the-badge&logo=bootstrap&logoColor=FFFFFF)](https://getbootstrap.com)||
|[![CSS](https://img.shields.io/badge/css%20-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=FFFFFF)](https://www.w3.org/TR/CSS/#css)||

## Utilities
### Terminal multiplexers
|Name|Weight|Description|
|-|-|-|
|[![Job Control](https://img.shields.io/badge/job_control%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](http://xahlee.info/linux/linux_job_control.html) 1|Minimalism|Builtin to the shell, *so simple~*, *so pure~*|
|[![Abduco](https://img.shields.io/badge/abduco%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://www.brain-dump.org/projects/abduco)|Very light|Some time terminal sessions is all you want, everything else is the job of the window manager  (I even make a session managers with it call [SSmana](https://gist.github.com/NNBnh/2e36c30a7c24d33fb3f5058f16a02c42))|
|[![Tab](https://img.shields.io/badge/tab%20-%234932E7.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://github.com/austinjones/tab-rs)|Light|It's like Abduco but with more features|
|[![Zellij](https://img.shields.io/badge/zellij%20-%237E9FBE.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://zellij.dev)|Meh|Written in [Rust](https://www.rust-lang.org): "At its core, it is a terminal multiplexer, but this is merely its infrastructure layer"|
|[![Screen](https://img.shields.io/badge/screen%20-%23A42E2B.svg?style=for-the-badge&logo=gnu&logoColor=FFFFFF)](https://www.gnu.org/software/screen)|Less meh|For [GNU](https://www.gnu.org) fan|
|[![Tmux](https://img.shields.io/badge/tmux%20-%231BB91F.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://github.com/tmux/tmux/wiki)|Meh|For [`ssh`](https://www.ssh.com/ssh) user|
|[![Byobu](https://img.shields.io/badge/byobu%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://www.byobu.org)|Bloat|For n00b|

### Download tool
Because now i move from writing shell script to [Python](https://www.python.org), i use [requests](https://pypi.org/project/requests) and don't often need a download tool. But when i do, i would use:

[![CURL](https://img.shields.io/badge/curl%20-%23073551.svg?style=for-the-badge&logo=curl&logoColor=FFFFFF)](https://curl.haxx.se)

> Q: Why not use [Wget2](https://www.gnu.org/software/wget) or [Aria2](https://aria2.github.io)?
>
> A: Just look at this [Download tool's comparison table](https://curl.se/docs/comparison-table.html).

### Selector
I no longer found a selector useful so i don't use any, but here is my ranking anyway:

|Name|Description|
|-|-|
|[![FZF](https://img.shields.io/badge/fzf%20-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=FFFFFF)](https://github.com/junegunn/fzf)|Extremely customizable|
|[![Skim](https://img.shields.io/badge/skim%20-%23000000.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://github.com/lotabout/skim)|Not as customizable as FZF, [it's exclusive feature](https://github.com/lotabout/skim#differences-to-fzf) isn't useful enough to use it over FZF|
|[![FZY](https://img.shields.io/badge/fzy%20-%23A8B9CC.svg?style=for-the-badge&logo=c&logoColor=333333)](https://github.com/jhawthorn/fzy)|Super fast and minimalistic, other than that it have nothing|

### System monitor
|Name|Description|
|-|-|
|[![PS](https://img.shields.io/badge/ps%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://en.wikipedia.org/wiki/Ps_(Unix)) 1|Builtin to almost all `*NIX` system, it follow the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy)|
|[![Procs](https://img.shields.io/badge/procs%20-%23000000.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://github.com/dalance/procs)|A replacement for `ps` written in [Rust](https://www.rust-lang.org), lighter than most other options but still pretty bloat compared to the real real `ps`|
|[![Glances](https://img.shields.io/badge/glances%20-%2359D16C.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://nicolargo.github.io/glances)|Have the most functionality|
|[![Bpytop](https://img.shields.io/badge/bpytop%20-%23FFA50A.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://github.com/aristocratos/bpytop)|Style and *Hackerman* looking but a bit clutter|
|[![Gotop](https://img.shields.io/badge/gotop%20-%23C1392B.svg?style=for-the-badge&logo=go&logoColor=FFFFFF)](https://github.com/xxxserxxx/gotop)|Clean and *gamer* looking|
|[![Htop](https://img.shields.io/badge/htop%20-%2330B0C0.svg?style=for-the-badge&logo=c&logoColor=FFFFFF)](https://htop.dev)|Meh, Glances is better|

> *For more, take a look at [Top's alternatives](https://github.com/xxxserxxx/gotop#alternatives).*

### Text banner generator
|Name|Description|
|-|-|
|[![PyFIGlet](https://img.shields.io/badge/pyfiglet%20-%233776AB.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](http://www.figlet.org)|Like FIGlet but integrate well with [Python](https://www.python.org)|
|[![FIGlet](https://img.shields.io/badge/figlet%20-%23A8B9CC.svg?style=for-the-badge&logo=c&logoColor=333333)](http://www.figlet.org)|Minimalistic and available everywhere|
|[![TOilet](https://img.shields.io/badge/toilet%20-%23A8B9CC.svg?style=for-the-badge&logo=c&logoColor=333333)](https://github.com/cacalabs/toilet)|Have a lot of bloat features, like color filter that can easily be replaced with [Lolcat](https://github.com/busyloop/lolcat) to follow the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well)|

### Matrix
|Name|Description|
|-|-|
|[![Unimatrix](https://img.shields.io/badge/unimatrix%20-%233776AB.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://github.com/will8211/unimatrix) 1|Every cool and customizable, the only drawback is that it's not widely available|
|[![Cmatrix](https://img.shields.io/badge/cmatrix%20-%23A8B9CC.svg?style=for-the-badge&logo=c&logoColor=333333)](https://github.com/abishekvashok/cmatrix)|It's available everywhere, that all...|