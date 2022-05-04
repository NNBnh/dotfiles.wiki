<h1 align="center"><u>Wh</u>y <u>I</u> <u>Ch</u>oose</h1>
<p align="center"><i>Why ~ ?</i></p>
<p align="center"><a href="https://www.youtube.com/watch?v=F5GjEwI8wEA"><img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/160/twitter/281/thinking-face_1f914.png"></a></p>

## 💡 About

People may ask:

> Why?

Here is a list of software that I have experience or knowledge of, what i choose and **why i choose**.
The lists have been sorted by most recommended to the least.

<br><br><br>

## 🖥️ System

### 💾 Operating system

<sup>**[Distro Chooser](https://distrochooser.de) and [Distro Watch](https://distrowatch.com/dwres.php?resource=major)**</sup>

Out of the three main Desktop OS, I choose [Linux](https://en.wikipedia.org/wiki/Linux) over Windows and MacOS because:
- It is fast, lightweight.
- It is [FOSS](https://wikipedia.org/wiki/Free_and_open-source_software).
- [It's the most privacy desktop OS](https://www.privacyguides.org/linux-desktop/overview).
- And most importantly it's customizability is endless.

Okay, next let's choose a [Linux distribution](https://wikipedia.org/wiki/Linux_distribution):
- I need a distro with rolling release so distros like [Debian](https://www.debian.org) won't fit me.
- I want a minimal/barebone distro so I can rice from the ground up, somethings like [Manjaro](https://manjaro.org) are too bloat for me.
- I also want a distro that have large packages repository, even Distros like [Void Linux](https://voidlinux.org) is not not enough. 
- This leave us with two options:

_#TODO_

| [![Nix OS](https://img.shields.io/badge/nixos%20-%235277C3.svg?style=for-the-badge&logo=nixos&logoColor=FFFFFF)](https://nixos.org) | [![Arch Linux](https://img.shields.io/badge/arch_linux%20-%231793D1.svg?style=for-the-badge&logo=arch-linux&logoColor=FFFFFF)](https://www.archlinux.org) |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |

> _If you have problem with NTFS volumes when dual-booting with Windows, try [this fix](https://askubuntu.com/a/1126434)._

<br>

### 🏞️ Desktop environment

<sup>**[List of desktop environments](https://wiki.archlinux.org/title/Desktop_environment#List_of_desktop_environments)**</sup>

Desktop environment are bloat and I now only use windows manager.
Using just windows manager is hard and take time to config and get used to,
other than that a windows manager can give you endless customizability freedom to build your lightning fast workflow.

> _Want to ditch the DE but feel missing the config app? Check out how to do [Setting from CLI](https://github.com/NNBnh/dots/wiki/setting)._

<details>
<summary>My old ranking</summary>

[![KDE Plasma](https://img.shields.io/badge/kde%20-%231D99F3.svg?style=for-the-badge&logo=kde&logoColor=FFFFFF)](https://www.kde.org/plasma-desktop)
- A [KDE](https://develop.kde.org/products/frameworks) base desktop environment.
- This is the most advanced and easy to customize desktop environment.
- It's perfect for new Linux user that looking to customizability because it can be rice to how ever you desire.

[![Gnome](https://img.shields.io/badge/gnome%20-%234A86CF.svg?style=for-the-badge&logo=gnome&logoColor=FFFFFF)](www.gnome.org)
- A [GTK](https://www.gtk.org) base desktop environment.
- It's very polished and consistent in design but it's very restrictive in terms of customization and you have to commit to it's workflow.

[![Pantheon](https://img.shields.io/badge/pantheon%20-%2364BAFF.svg?style=for-the-badge&logo=elementary&logoColor=FFFFFF)](https://elementary.io)
- A well designed Mac-like desktop environment.

[![Deepin](https://img.shields.io/badge/deepin%20-%23007CFF.svg?style=for-the-badge&logo=deepin&logoColor=FFFFFF)](https://www.deepin.org/en/dde)
- A modern desktop environment for people who addicted to blur-glossy-glass effect.

[![LXDE](https://img.shields.io/badge/lxde%20-%23ED4933.svg?style=for-the-badge&logo=hack-the-box&logoColor=FFFFFF)](https://www.lxde.org)
- LXDE embodies the traditional [Unix philosophy](https://wikipedia.org/wiki/Unix_philosophy) of modularity and re-usability.
- Recommend to use as a backup desktop environment along side your window manager.

[![XFCE](https://img.shields.io/badge/xfce%20-%232284F2.svg?style=for-the-badge&logo=xfce&logoColor=FFFFFF)](https://xfce.org)
- Like LXDE, XFCE embodies the traditional [Unix philosophy](https://wikipedia.org/wiki/Unix_philosophy) but not as lightweight.
- It is actually slower than KDE so it's not recommend to use it over KDE.
- But could also be used as a backup desktop environment along side your window manager.

</details>

<br>

### 🪟 Windows manager

<sup>**[List of windows managers](https://wiki.archlinux.org/title/Window_manager#List_of_window_managers)**</sup>

I used to use an advanced tiling WM but after I read [this post](http://xahlee.info/linux/why_tiling_window_manager_sucks.html), I switching to using a floating WM. When I first reading the post, I hate it, I think it is stupid, he just using the wrong way... But then I realize that my workflow rarely need tiling windows in a complex way to begin with:
- When I'm using GUI app with my [pointer device](https://github.com/NNBnh/dots/wiki/keyboard#%EF%B8%8F-pointer-device), I always full screen the apps.
- When using the terminal or text editor, I just want to look at the focus window and see no value of looking at 3-4 terminal at the same time.
- Tiling 3-4 windows on the screen make everything cramped, the only advantage of this is to easily interact things between windows with a mouse which contradict with my keyboard focus workflow.
- The most complex tiling that I ever done is tiling the text editor and the document side to side, and even then I rarely rarely do so.

_#TODO_

<br>

### ➖ Bar

<sup>**[List of bars](https://wiki.archlinux.org/title/List_of_applications#Taskbars)**</sup>

All I used to need a bar to show me time, battery percent and windows list.
But now no longer need it because I prefer to use applications in full screen,
then display those information on [`menu4all`](https://github.com/NNBnh/dots/wiki/keyboard#-workflow).

<details>
<summary>My old ranking</summary>

- [**Terminal**](https://sw.kovidgoyal.net/kitty/kittens/panel/?highlight=panel#command-line-interface) : In theory, you could do some WM magic to create a 1 line height terminal as a bar then create a script that loop continuously to fetch information, or use [Kitty terminal](https://sw.kovidgoyal.net/kitty/kittens/panel/?highlight=panel#command-line-interface).
- [**Lemonbar**](https://github.com/LemonBoy/bar) : Most lightweight bar, no function built-in, you write and theme your bar with just a script.
- [**Waybar**](https://github.com/Alexays/Waybar) : It's use css to style so the customizability are endless.
- [**Polybar**](https://polybar.github.io) : Very customizable but not as good as Waybar.
- [**Tint2**](https://wiki.archlinux.org/title/Tint2) : Although it's a bit limit, it's very easy to config, maybe that it's all you need.

> 📢 **Honorable Mention**
>
> [**Winbar**](https://github.com/jmanc3/winbar) : If you miss Windows taskbar, give this a try.

</details>

<br>

### 🔤 Font

- [**Iosevka**](https://typeof.net/Iosevka) ! by [Belleve](https://github.com/be5invis):
  - It have a bunch of stylistic to choose from.
  - Iosevka is narrower than other fonts. If you're like me and want it to have a similar width as other fonts, use the extended variant.
  - It's also have it pair with [Sarasa Gothic](https://github.com/be5invis/Sarasa-Gothic): _"a CJK programming font based on Iosevka and Source Han Sans"_ for Chinese and Japanese support.
  - Iosevka is [customizable](https://typeof.net/Iosevka/customizer) meaning you can create your own fonts with it, I've created and used my own Iosevka-base font call [Bmono](https://github.com/NNBnh/bmono).
- [**JetBrains Mono**](https://www.jetbrains.com/lp/mono) from [JetBrains](https://www.jetbrains.com):
  - It's a pretty well designed font but I still prefer Iosevka more.
- [**Fira Code**](https://github.com/tonsky/FiraCode) by [Nikita Prokopov](https://github.com/tonsky):
  - It's [Fira Mono](https://mozilla.github.io/Fira) is made by [Mozilla](https://www.mozilla.org) but with ligatures.
  - Because of this, it's typography (IMO) doesn't feel as clean and professional as above fonts.
  - But it have the best set of programing ligatures.

> _You can add programing ligatures to any fonts with [Ligaturizer](https://github.com/ToxicFrog/Ligaturizer)._

<br><br><br>

## ⚡️ Applications

### 📟 Terminal emulator

<sup>**[List of terminal emulators](https://wiki.archlinux.org/title/List_of_applications/Utilities#Terminal_emulators)**</sup>

- [**Kitty**](https://sw.kovidgoyal.net/kitty) !
  - Kitty has everything I need but also has a lot of bloated features that conflict with a terminal multiplexer or other tool.
  - It have [great graphics rendering](https://sw.kovidgoyal.net/kitty/graphics-protocol.html).
- [**ST**](https://st.suckless.org)
  - It's follow [Suckless philosophy](https://suckless.org/philosophy), you have to compile and add a bunch of patches to ST yourself to config which it's suck more.
  - But with [ST-flexipatch](https://github.com/bakkeby/st-flexipatch) we are able to transform ST into [a decent terminal](https://github.com/NNBnh/superb-st).
  - But it's still difficult to install compare to other terminal.
  - It's is a bit janky some time.
- [**Alacritty**](https://github.com/alacritty/alacritty)
  - _"Alacritty is the fastest terminal emulator in existence"
  - Except some [bloated features](https://github.com/alacritty/alacritty/blob/master/docs/features.md), it's very minimal.
  - Deal breaker: [ligatures is not supported](https://github.com/alacritty/alacritty/issues/50).

<br>

### 📁 Files manager

<sup>**[List of files managers](https://wiki.archlinux.org/title/List_of_applications/Utilities#File_managers)**</sup>

I no longer use a dedicated files manager,
I instead have a more minimal approach for files management through my shell (learn more on [this article](https://github.com/NNBnh/dots/wiki/files-manager)).

> 📢 **Honorable Mention**
>
> [**RPG CLI**](https://github.com/facundoolano/rpg-cli)
> - _"Your filesystem as a dungeon!"_
> - It's command-line interface can be used as a `cd` replacement where you randomly encounter enemies as you change directories.

<details>
<summary>My old ranking</summary>

| Name | Weight | Description |
| --- | --- | --- |
| [**LF**](https://github.com/gokcehan/lf) | Light | Very customizable and follows the [Unix philosophy](https://wikipedia.org/wiki/Unix_philosophy), You have to write the script for whatever functionality you want. |
| [**XPLR**](https://github.com/sayanarijit/xplr) | Meh | Although it's UI kind of overwhelming, it's extremely hackable and integrate well with other CLI tools. |
| [**CliFM**](https://github.com/leo-arch/clifm) | Meh | Shell-like terminal file manager, a pretty cool concept but I wish to have all of it's feature on the shell I'm using and not have to enter a new shell that only good for files management. |
| [**NNN**](https://github.com/jarun/nnn) | Bloat | Way faster and more customizable than Ranger with [too many features](https://github.com/jarun/nnn#features). |
| [**Ranger**](https://github.com/ranger/ranger) | Bloat | Slow and hard/limit to customize. |
| [**VIFM**](https://vifm.info) | Bloat | Faster than Ranger but have an outdated design and again: hard/limit to customize. |

</details>

<br>

### 🎞️ Media player

I realized that the browser can play media pretty well, it's fit for my need, I no longer need a dedicated media player.

<details>
<summary>My old ranking</summary>

- [**MPV**](https://mpv.io) : Extremely lightweight/minimal but still powerful.
- [**VLC**](https://www.videolan.org/vlc) : Pretty customizable and features bloat but have clutter UI/UX.

</details>

<br>

### 🖼️ Image viewer

Similar to media player, the browser can view local images acceptable.

<details>
<summary>My old ranking</summary>

| Name | Weight | Customizable | Description |
| --- | --- | --- | --- |
| [**MPV**](https://mpv.io) | Light | Most advance | MPV is secretly a good image viewer. Use [MPV Image Viewer](https://github.com/occivink/mpv-image-viewer) to turn MPV into a perfect image viewer. |
| [**IMV**](https://github.com/eXeC64/imv) | Light | Easy | Very customizable and minimalistic, it also supports Wayland natively. |
| [**Qview**](https://interversehq.com/qview) | Light | Meh | Minimal and clean like IMV but have little to no customizability. It's can also run on Windows. |
| [**SXIV**](https://github.com/muennich/sxiv) | Light | Hard | It's follow [Suckless philosophy](https://suckless.org/philosophy), you have to compile SXIV yourself to config which it's suck more. |
| [**FEH**](https://feh.finalrewind.org) | Meh | Meh | Meh. |

> _If you only use MPV as image viewer then it's pretty bloat, but if you already used it as a media player then it's definitely lighter than having a dedicated image viewer._

> 📢 **Honorable Mention**
>
> | Name | Weight | Customizable | Description |
> | --- | --- | --- | --- |
> | [**Image Glass**](https://imageglass.org) | Meh | Advance | It's only run on Windows but it's is the best image viewer for Windows, it's well design with enough feature to even do some light modification but not too bloat. |

</details>

<br>

### 🌏 Web browser

> Web browser plus:
> - Document viewer
> - Image viewer
> - Media player
> - Office suite ([OnlyOffice](http://www.onlyoffice.com))
> - Image manipulation ([Photopea](https://www.photopea.com))
> - Vectors design ([Figma](https://www.figma.com))

[![Firefox](https://img.shields.io/badge/firefox%20-%23FF7139.svg?style=for-the-badge&logo=firefox-browser&logoColor=FFFFFF)](https://www.mozilla.org/en-US/firefox/new) !
- [It's the best privacy desktop browser](https://www.privacyguides.org/browsers/#desktop-only-recommendations) but you have to hardening it.
- It's not Chromium-based.
- It integrate very well will [Home manager](https://github.com/nix-community/home-manager).
- Customizing is [easy](https://color.firefox.com) and [advance with user-defined CSS](https://www.reddit.com/r/firefox/wiki/userchrome).

[![UnGoogle Chromium](https://img.shields.io/badge/ug_chromium%20-%234285F4.svg?style=for-the-badge&logo=google-chrome&logoColor=FFFFFF)](https://github.com/Eloston/ungoogled-chromium)
- _"UnGoogle Chromium is Google Chromium, sans dependency on Google web services, features tweaks to enhance privacy, control, and transparency"_
- It's the best privacy Chromium-based desktop browser that come with great privacy setting out of the box.
- These is some debates about UG Chromium privacy and [why is not be added to Privacy Guides](https://github.com/privacytools/privacytools.io/issues/1973).

[![Brave](https://img.shields.io/badge/brave%20-%23FB542B.svg?style=for-the-badge&logo=brave&logoColor=FFFFFF)](https://brave.com)
- [It's no longer be recommended on Privacy Guides](https://github.com/privacytools/privacytools.io/pull/1169).
- _UnGoogle Chromium > Brave_.

[![Chrome](https://img.shields.io/badge/chrome%20-%234285F4.svg?style=for-the-badge&logo=google-chrome&logoColor=FFFFFF)](https://www.google.com/chrome)
- If you aren't rely too much on Google services (and you shouldn't), use anything but Chrome.

> 📢 **Honorable Mention**
>
> [![Cốc Cốc](https://img.shields.io/badge/cốc_cốc%20-%234FBA69.svg?style=for-the-badge&logo=c&logoColor=FFFFFF)](https://coccoc.com)
> - It's have a bunch of features aim for Vietnamese, most of them are bloated and can be achived via add-ons except one killer feature: The media downloader can detect media on any website and download it at any quality or format, this is way more powerfull than any video/audio downloader add-ons most work like crap, some time it can even out-shine [`youtube-dl`](https://youtube-dl.org) because [`youtube-dl`](https://youtube-dl.org) can't process every website but Cốc Cốc does.
>
> [![Vivaldi](https://img.shields.io/badge/vivaldi%20-%23EF3939.svg?style=for-the-badge&logo=vivaldi&logoColor=FFFFFF)](https://vivaldi.com)
> - Ultra bloat browser.
> - It's have a ton of customizable options but most of them doesn't satisfy my need, I found Firefox's customizability to be much more appealing.
>
> [![Edge](https://img.shields.io/badge/edge%20-%230078D7.svg?style=for-the-badge&logo=microsoft-edge&logoColor=FFFFFF)](https://microsoftedgewelcome.microsoft.com)
> - If you are a Windows user, it's pre-installed so you don't need to install Chrome, that all.

> _Also take a look at [/wg/ - /stpg/](https://stpg.tk) if you want create your own startpages._

<br><br><br>

## 👓 Productivity

### 📝 Text editor

<!--#TODO-->

|Name|Conscience|UI|Weight|Customizable|Description|
|-|-|-|-|-|-|
|[![Pepper](https://img.shields.io/badge/pepper%20-%233C3836.svg?style=for-the-badge&logo=rust&logoColor=FFFFFF)](https://github.com/vamolessa/pepper) !|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|TUI|Minimalism|Very easy|Probably the best designed text editor that I know of. It's have a strong Ideology, more minimal than Neovim and Helix but still have enough features (like LSP support) out of the box unlike Kakoune. Still in development.|
|[![Helix](https://img.shields.io/badge/helix%20-%23502E66.svg?style=for-the-badge&logo=sublime-text&logoColor=FFFFFF)](https://helix-editor.com)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|TUI|Minimalism|Very easy|Its ideology is very similar to Kakoune but it have a way better design. Also Helix have a bunch of [built-ins goodies](https://github.com/helix-editor/helix#features) but some time feel really bloated.|
|[![Kakoune](https://img.shields.io/badge/kakoune%20-%23F9765A.svg?style=for-the-badge&logo=kodi&logoColor=FFFFFF)](https://kakoune.org)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|TUI|Minimalism|Very easy|Have even better default and easier to config than Emacs and Neovim. It's build from the ground up with a [philosophy](http://kakoune.org/why-kakoune/why-kakoune.html) in mind, Kakoune is extremely minimalistic, flexible and have a potential to be the best TUI text editor if it's more popular.|
|[![Neovim](https://img.shields.io/badge/neovim%20-%2357A143.svg?style=for-the-badge&logo=neovim&logoColor=FFFFFF)](https://neovim.io)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|TUI and [a lot of epic GUI](https://github.com/neovim/neovim/wiki/Related-projects#gui)|Light|Easy|"Vim-fork focused on extensibility and usability", Have better default and easier to config than Emacs.|
|[![Vim](https://img.shields.io/badge/vim%20-%23019733.svg?style=for-the-badge&logo=vim&logoColor=FFFFFF)](https://www.vim.org)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|TUI and [a shitty GUI](https://vimhelp.org/gui.txt.html)|Light|Easy|[_Neovim > Vim_](https://neovim.io/doc/user/nvim.html#nvim-from-vim).|
|[![Emacs](https://img.shields.io/badge/emacs%20-%237F5AB6.svg?style=for-the-badge&logo=gnu-emacs&logoColor=FFFFFF)](https://www.gnu.org/software/emacs)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|GUI and a shitty TUI|Bloat|Most advance|Extremely customizable but takes a lot of time to config and still dissatisfied.|
|[![VScodium](https://img.shields.io/badge/vscodium%20-%23007ACC.svg?style=for-the-badge&logo=visual-studio-code&logoColor=FFFFFF)](https://vscodium.com)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software) (tamed evil)|GUI|Bloat|Advance|"Free/Libre Open Source Software Binaries of VSCode", it's have the best [LPS](https://langserver.org) support.|
|[![VScode](https://img.shields.io/badge/vscode%20-%23007ACC.svg?style=for-the-badge&logo=visual-studio-code&logoColor=FFFFFF)](https://code.visualstudio.com)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software) (semi evil)|GUI|Bloat|Advance|[_VScodium > VScode_](https://vscodium.com/#why).|
|[![Atom](https://img.shields.io/badge/atom%20-%2366595C.svg?style=for-the-badge&logo=atom&logoColor=FFFFFF)](https://atom.io)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software) (semi evil)|GUI|Meh|Semi advance|Booting up a bit slow, more customizable (but harder) than VScode and VScodium.|
|[![Sublime](https://img.shields.io/badge/sublime%20-%23FF9800.svg?style=for-the-badge&logo=sublime-text&logoColor=FFFFFF)](https://www.sublimetext.com)|Meh|GUI|Meh|Meh|Booting up very fast, (often pop up asking you to buy license but you can use it forever, just like Winrar).|
|[![Notepad++](https://img.shields.io/badge/notepad++%20-%2390E59A.svg?style=for-the-badge&logo=notepad%2B%2B&logoColor=333333)](https://notepad-plus-plus.org)|[FOSS](https://wikipedia.org/wiki/Free_and_open-source_software)|GUI|Light|Nope|A text editor that Windows should have by default, very lacking in features and customizable.|

<br>

### 🖌️ Image editor

I no longer use a dedicated image editor,
I now draw illustrator and pixel art on Blender to fit my 3D modeling workflow.
I rarely need to manipulate image, but if I do, I will use [Photopea](https://www.photopea.com).

<details>
<summary>My old ranking</summary>

[![Krita](https://img.shields.io/badge/krita%20-%233BABFF.svg?style=for-the-badge&logo=krita&logoColor=FFFFFF)](https://krita.org)
- It's the best [FOSS](https://wikipedia.org/wiki/Free_and_open-source_software) drawing software.
- Krita focuses a lot on drawing but is not super great for manipulating images.

[![GIMP](https://img.shields.io/badge/gimp%20-%235C5543.svg?style=for-the-badge&logo=gimp&logoColor=FFFFFF)](https://www.gimp.org)
- Also [FOSS](https://wikipedia.org/wiki/Free_and_open-source_software).
- It's a pretty good image manipulation.
- Have some janky UX.
- It integrate well with GTK environment and theme.

[![Photopea](https://img.shields.io/badge/photopea%20-%2318A497.svg?style=for-the-badge&logo=photopea&logoColor=FFFFFF)](https://www.photopea.com)
- Image editor but it's a web app, pretty good for a quick picture edit.

[![Pixlr](https://img.shields.io/badge/pixlr%20-%23166969.svg?style=for-the-badge&logo=canonical&logoColor=FFFFFF)](https://pixlr.com/e)
- Another web app image editor, this is my first image editor that I use (other than MS paint)
- It used to have fewer ads than the last time I check.

[![Photoshop](https://img.shields.io/badge/photoshop%20-%2331A8FF.svg?style=for-the-badge&logo=adobe-photoshop&logoColor=FFFFFF)](https://alternativeto.net/software/adobe-photoshop)
- It was heavy, laggy and crash all the time.
- Then I switched away from Adobe's products my life's quality improve.
  > _If you looking for Photoshop alternative and don't like above tools, check out [Affinity Photo](https://affinity.serif.com/en-gb/photo)._

> 📢 **Honorable Mention**
>
> [![Aseprite](https://img.shields.io/badge/aseprite%20-%237D929E.svg?style=for-the-badge&logo=aseprite&logoColor=FFFFFF)](https://www.aseprite.org)
> - Not _free_ but [OSS](https://wikipedia.org/wiki/Open-source_software).
> - It's the best pixel-art focus drawing tool.

</details>

<br>

### 🎥 Graphic editor

| [![Blender](https://img.shields.io/badge/blender%20-%23F5792A.svg?style=for-the-badge&logo=blender&logoColor=FFFFFF)](https://www.blender.org) | Motion graphics + 3D modeling + Drawing + Video editor |
| --- | --- |

- Blender can create 3D motion graphics and 2D animation
- It's a great 3D modeling tool for creating game asset
- It's a surprisingly good drawing software for 2D.
- Can use as a hardcore video editor.

<br>

### 🎮 Game engine

[![Godot](https://img.shields.io/badge/godot%20-%23478CBF.svg?style=for-the-badge&logo=godot-engine&logoColor=FFFFFF)](https://godotengine.org) !
- Godot is the fastest growing game engine.
- It is as powerful as GameMaker 2D (or even better) in making 2D game and threatens to beat Unity and Unreal in making 3D game.
- Godot is also [FOSS](https://wikipedia.org/wiki/Free_and_open-source_software) and very light (less than 50MB) so give it a try first.

[![GameMaker](https://img.shields.io/badge/gamemaker%20-%238CD248.svg?style=for-the-badge&logo=nintendo-gamecube&logoColor=FFFFFF)](https://www.yoyogames.com)
- GameMaker 2D is alright, just don't think about making a 3D game with it.

[![Unreal Engine](https://img.shields.io/badge/unreal_engine%20-%23313131.svg?style=for-the-badge&logo=unreal-engine&logoColor=FFFFFF)](https://www.unrealengine.com)
- A very good choice if you want to make a AAA-like 3D game.

[![Unity](https://img.shields.io/badge/unity%20-%23000000.svg?style=for-the-badge&logo=unity&logoColor=FFFFFF)](https://unity.com)
- It's the most popular game engine, you can find a lot of tutorials and asset...
- You can make a shitty game without touching a single line of code (don't).
- The drawback is that Unity is very heavy and ten to crash.

> 📢 **Honorable Mention**
>
> <sup>**[List of fantasy consoles](https://paladin-t.github.io/fantasy)**</sup>
>
> [**TIC-80**](https://tic80.com)
> - A great alternative to [PICO-8](https://www.lexaloffle.com/pico-8.php) that [FOSS](https://wikipedia.org/wiki/Free_and_open-source_software).
> - Probably the best [fantasy console](https://wikipedia.org/wiki/Fantasy_video_game_console) because:
>   - It come with sprites, maps, SFX and music editor.
>   - It's support a bunch of languages (Lua, Ruby, ...).
>   - It have a perfect amount of freedom.

<br><br><br>

## ⌨️ Programing

### 🐚 Interactive shell

<sup>**[List of shell](https://wiki.archlinux.org/title/Command-line_shell#List_of_shells) and [Alternative Shells](https://github.com/oilshell/oil/wiki/Alternative-Shells)**</sup>

> _I rank these shells only by it's interactive usage and some light shell scripting._

> _This list dosen't include specs comparison. For that, take a look at [Comparison of command shells](https://wikipedia.org/wiki/Comparison_of_command_shells)._

[![Xonsh](https://img.shields.io/badge/xonsh%20-%233776AB.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://xon.sh) !
- Basically [Python](https://www.python.org) (yes, the real interactive Python) with better shell integration.
- What make this (IMHO) better than Powershell is because:
  - Python is already a general purpose full-fresh programing language.
  - Python is a popular alternative to Bash in shell scripting.
  - Xonsh come with [many interactive features](https://xon.sh/contents.html#comparison) which Powershell lacking.

[![Elvish](https://img.shields.io/badge/elvish%20-%2355BB55.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://elv.sh)
- This shell is like if Powershell's modern language features are combined with FISH's interactive features.
- It's built-in menu system is extremely powerful, it can become a tab completion selector, command/directory history searcher and even a files manager.

[![FISH](https://img.shields.io/badge/fish%20-%23D01F30.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://fishshell.com)
- It's the most popular non-`POSIX` shell.
- It's lived up to its name as a "friendly interactive shell" because it have many interactive features without requiring extensive configuration.

[![Powershell](https://img.shields.io/badge/powershell%20-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=FFFFFF)](https://github.com/powershell/powershell)
- Is it a shell with modern language features? Nah! More like a [C#](https://docs.microsoft.com/en-us/dotnet/csharp) variant with shell syntax.
- [It's consistent and well design](http://xahlee.info/comp/why_i_love_powershell.html) but doesn't offer many interactive features compare to other shell.

[![Zsh](https://img.shields.io/badge/zsh%20-%237ED1FF.svg?style=for-the-badge&logo=gnu-bash&logoColor=333333)](https://wiki.archlinux.org/index.php/Zsh)
- Because it's (mostly) compatible with Bash, Zsh's the most popular shell out there.
- By default it doesn't offer much interactive features and most must be enable manually or installed through plugins.
- Luckily Zsh is extremely extendable because of it's plugins ecosystem by its dedicated community.
- It's took a lot of time and effort to config but even then you might still feel unsatisfied.

[![Bash](https://img.shields.io/badge/bash%20-%234EAA25.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://www.gnu.org/software/bash)
- It's too old and barebone in term of interactive features, use anything else but it.

> 📢 **Honorable Mention**
>
> [![Hilbish](https://img.shields.io/badge/hilbish%20-%23EC72BC.svg?style=for-the-badge&logo=lua&logoColor=FFFFFF)](https://github.com/Rosettea/Hilbish)
> - Basicly using [Lua](https://www.lua.org) as shell, still WIP and unusable.
>
> [![Nushell](https://img.shields.io/badge/nushell%20-%23389D70.svg?style=for-the-badge&logo=accenture&logoColor=FFFFFF)](https://www.nushell.sh)
> - It's an alternative to Powershell, still WIP and unusable.

<br>

### 📜 Scripting language

<sup>**[List of scripting languages](https://wikipedia.org/wiki/Scripting_language)**</sup>

[![Ruby](https://img.shields.io/badge/ruby%20-%23CC342D.svg?style=for-the-badge&logo=ruby&logoColor=FFFFFF)](https://www.ruby-lang.org) !
- Because of the significant similarity to shell script, it's the best alternative to shell script.
- It's take the convenient design of Python and improve upon it, no more [off-side rule](http://xahlee.info/comp/python_syntax_design_indentation_vs_nesting.html) or [list comprehension](http://xahlee.info/comp/list_comprehension.html).
- Ruby give user more options but still extremely consistent at the same time.

[![Lua](https://img.shields.io/badge/lua%20-%232C2D72.svg?style=for-the-badge&logo=lua&logoColor=FFFFFF)](https://www.lua.org)
- _"Lua is the most underrated programing language"_
  - It's super tiny and portable.
  - It's design is more simple than Python.
  - And probably the fastest scripting language.
- But I still prefer the convenient of Ruby.

[![Python](https://img.shields.io/badge/python%20-%233776AB.svg?style=for-the-badge&logo=python&logoColor=FFFFFF)](https://www.python.org)
- It's one of the most popular scripting language, it's easy to write but run a bit slow.
- Although it isn't as portable as shell script, it's still pre-install on many big OS or come with many popular software.

[![Shell](https://img.shields.io/badge/shell%20-%23000000.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://wikipedia.org/wiki/POSIX)
- Any [`POSIX` compliance](https://wikipedia.org/wiki/POSIX) shell that encouraging users write portable shell scripts (e.g: [Dash](http://gondor.apana.org.au/~herbert/dash)), this mean the products can be easily install and run on any `*NIX` OS without much dependencies.
- The language is quite easy to write small CLI utilities but if the product has more than 50 lines of code it will be really frustrating to maintain, for that reason I now switch to some more main stream scripting language.
  > _But if you still want to write shell script I highly recommend you to use [shellharden](https://github.com/anordal/shellharden) or [shellcheck](https://github.com/koalaman/shellcheck)._

[![Perl](https://img.shields.io/badge/perl%20-%2339457E.svg?style=for-the-badge&logo=perl&logoColor=FFFFFF)](https://www.perl.org)
- Although it's better than Bash, Perl is less portable than Bash and have many [Criticism](https://wikipedia.org/wiki/Perl#Criticism).

[![Bash](https://img.shields.io/badge/bash%20-%234EAA25.svg?style=for-the-badge&logo=gnu-bash&logoColor=FFFFFF)](https://www.gnu.org/software/bash)
- Doesn't better much than Dash and doesn't even that portable.

<br><br><br>

## 🧰 Utilities

### ➡️ Shell prompt

I realized that I don't need a bloat prompt, most of the information it's show are unnecessary or something I comfortable writing a quick command to check if I want.
- All I want out of a prompt is to display the current working directory, which I can easily achieve in my shell config.
- My shell have an event hook that print out the exit code of the program if it's not 0.

<details>
<summary>My old ranking</summary>

- [**Starship**](https://starship.rs)
  - One of the few cross shell prompt.
  - Inspired by [Spaceship](https://spaceship-prompt.sh).
  - It's written in Rust so it's lightning fast.
  - Also [pretty customizable](https://github.com/starship/starship/discussions/1107).
- [**Powerlevel10k**](https://github.com/romkatv/powerlevel10k)
  - Zsh only.
  - It have a [configuration wizard](https://github.com/romkatv/powerlevel10k#configuration-wizard) to generate a config based on your preferences.
  - Have too much features (bloat).
  - Quite overwhelming to customizable.

</details>

> _If you looking for a way to write your own prompt with language other than the shell you are using, check out [DIYship](https://github.com/info-mono/diyship)._

<br>

### ℹ️ Sysfetch

<sup>**[List of fetch tools](https://github.com/beucismis/awesome-fetch)**</sup>

I have realized that I didn't actually need a dedicated tool to get my system information. I only need it to show flex my rice on Reddit, so I just write a new fetch script and `cat` it when taking screenshot for my rice.

<details>
<summary>My old ranking</summary>

- [**Bfetch**](https://github.com/NNBnh/bfetch) : This is just a framework to display your own sysfetch script, a bit slow.
- [**Neofetch**](https://github.com/dylanaraps/neofetch) : Bloat but have everything that you need to fetch out of your system.
- [**Pfetch**](https://github.com/dylanaraps/pfetch) : Lighter and Faster than Neofetch but with less feature.

</details>

<br>

### ❇️ Terminal multiplexers / session management

<sup>**[List of terminal multiplexers](https://wiki.archlinux.org/title/List_of_applications#Terminal_multiplexers)**</sup>

I no longer found a terminal multiplexers or session management useful anymore.
If I want, I just use a [job control](http://xahlee.info/linux/linux_job_control.html) provided by the command shell or just open another terminal if on a WM.

> 📢 **Honorable Mention**
>
> - [**Tab**](https://github.com/austinjones/tab-rs) : It's like [Abduco](https://www.brain-dump.org/projects/abduco) but with more features.
> - [**VTM**](https://github.com/netxs-group/vtm) : A beautiful terminal multiplexer with a full floating/tiling window manager + blur...

</details>

<br>

### ✂️ Media manipulation

- [**FFmpeg**](https://ffmpeg.org) : Can manipulate image/video/audio and convert between them. Although for image it isn't as advance as ImageMagick, it can do anything that I need.
- [**ImageMagick**](https://imagemagick.org) : Very powerful but can only manipulate image.

> 📢 **Honorable Mention**
>
> [**Autotyler**](https://wareya.github.io/webtyler) : An autotile conversion tool for turning small/incomplete autotile tilesets into complete, fleshed-out ones.

<br>

### 📥 Download tool

Because now I move from writing shell script to [Ruby](https://www.ruby-lang.org), i use [`net/http`](https://jhawthorn.github.io/curl-to-ruby) and don't often need a download tool. But when i do, i would use [Curl](https://curl.haxx.se).

> Q: Why not use [Wget2](https://www.gnu.org/software/wget) or [Aria2](https://aria2.github.io)?
>
> A: Just look at this [Download tool's comparison table](https://curl.se/docs/comparison-table.html).

> _Also check out [Awesome console services](https://github.com/chubin/awesome-console-services)!_

</details>

<br>

### 🎨 Color schemes manager

I don't need a color schemes manager anymore. I realize that:
1. Most of my software are:
  - GUI applications that aren't easy/impossible to theme.
  - TUI applications configured to utilize the terminal default colors therefore adapt automatically when the terminal change colors.
2. The only two things that I want to manage their appearance are the terminal and the windows manager. Which I want a lot of control not just over their color but also font, opacity... That writing my own script to manage would be a way better approach.
3. I don't change my color schemes much often.

<details>
<summary>My old ranking</summary>

- [**Flavours**](https://github.com/misterio77/flavours) : A manager/builder for [Base16](http://www.chriskempson.com/projects/base16): the biggest color scheme ecosystem, but can only set 8 terminal's colors.
- [**Wpgtk**](https://github.com/deviantfero/wpgtk) : Pywal with some more feature and can set 16 terminal's colors.
- [**Pywal**](https://github.com/dylanaraps/pywal) : A pretty good schemes manager has supported [a decent amount of software](https://github.com/dylanaraps/pywal/wiki/Customization#table-of-contents), but can only set 8 terminal's colors.
- [**BUI**](https://github.com/superb-ui/bui) : It's was created for my personal uses, at that point i thought that config with environment variables would be a good idea... It's not, please don't use this, it's very janky.

</details>