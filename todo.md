<h1 align="center"><code>#TODO</code></h1>
<p align="center">Hope someone make this dream come true</p>

## About
This my `#todo` list, list of things that i wish i (or anyone) could make theme exist.

## Contents
- [About](#about)
- [Contents](#contents)
- [Bterminal](#bterminal)
- [Backpack](#backpack)
- [Editor](#editor)
- [Container](#container)
- [Other](#other)

## Bterminal
[ST-base](https://st.suckless.org) terminal with:
- Windows:
  - [Alpha](https://st.suckless.org/patches/alpha)
  - [Any size](https://st.suckless.org/patches/anysize)
  - [Vert center](https://st.suckless.org/patches/vertcenter)
  - [Themed cursor](https://st.suckless.org/patches/themed_cursor)
  - [Hide cursor](https://st.suckless.org/patches/hidecursor)
  - [Spoiler](https://st.suckless.org/patches/spoiler)
  - [Desktop entry](https://st.suckless.org/patches/desktopentry) *(missing)*
  - [Net wm icon](https://st.suckless.org/patches/netwmicon) *(missing)*
- Display:
  - [Bold is not bright](https://st.suckless.org/patches/bold-is-not-bright)
  - [Ligatures](https://st.suckless.org/patches/ligatures)
  - [Wide glyphs](https://www.reddit.com/r/suckless/comments/jt90ai/update_support_for_proper_glyph_rendering_in_st/)
  - [Sync](https://st.suckless.org/patches/sync) *(missing)*
- Escapes:
  - [Blinking cursor](https://st.suckless.org/patches/blinking_cursor) *(missing)*
  - [Osc 10 11 12 2](https://st.suckless.org/patches/osc_10_11_12_2) *(missing)*
  - [Xclearwin](https://st.suckless.org/patches/xclearwin) *(missing)*
  - [Undercurl](https://st.suckless.org/patches/undercurl) *(missing)*
- Inputs:
  - [Del key](https://st.suckless.org/patches/delkey) *(missing)*
  - [Univer scroll](https://st.suckless.org/patches/universcroll) *(missing)*
- Supports:
  - Sixel
  - [W3M](https://st.suckless.org/patches/w3m)
  - [Working dir](https://st.suckless.org/patches/workingdir)
  - St-embedder
  - [Emoji](https://www.youtube.com/watch?v=f9qNXV01yzg)

> *Maybe even [Kitty's Extensions to the xterm protocol](https://sw.kovidgoyal.net/kitty/protocol-extensions.html).*

Using [st-flexipatch](https://github.com/bakkeby/st-flexipatch)

Then [Create Portable Packages With AppImage](https://youtu.be/Wy63jwjpNg4).

## Backpack
A "all for one" package manager, a package manager wrapper that works on any distro that finds and matches an exact package between the package manager.

Example:

```sh
bpack install godot
```

|Package manager|What it's actually run|
|-|-|
|[APT](https://wiki.debian.org/Apt)|`apt install godot3`|
|[AUR](https://wiki.archlinux.org/index.php/Arch_User_Repository)|`yay -Sy godot-bin`|
|[XBPS](https://docs.voidlinux.org/xbps/index.html)|`xbps-install --sync godot`|

~~it's package repository will be a `.json` or `.toml` file kile this:~~

```toml
[godot]
description = "An advanced, feature packed, multi-platform 2D and 3D game engine"
url = "http://www.godotengine.org"
licenses = "MIT"
apt = "godot3"
aur = "godot-bin"
xbps = "godot"

# ...
```

~~People can help add or improve packages on package repository like how [Launchbox](https://gamesdb.launchbox-app.com) manager it database.~~

###### ~~Should take a look at [Repology](https://repology.org).~~

Use [Repology](https://repology.org) directly.

## Editor
- **Text field**: [XI](https://xi-editor.io) frontend
  - Have all [Kakoune](http://kakoune.org) cool feature (or be a [Kakoune](http://kakoune.org) remake)
  - Use I-beam cursor base selection/interaction
  - It be any size smaller than the terminal, can be use inside a CLI environment as a realine or even as a prompt to run command inside itself
    - Send text to any program or shell (`sh`, `bash`, `zsh`, `fish`, `xonsh`, `python`, ...)
  - Can hide input to `***` or `   ` (*nothings*) for enter password
  - Mouse support
  - Can remap key-bind
  - Can themes with **ANSIly** and respect terminal theming like [`bui-terminal`](https://github.com/NNBnh/bui-terminal)
  - Integrate well with shell and other programs below
- **ANSIly**: CLI tool that add colors to a text stream like [colout](https://nojhan.github.io/colout) or [BAT](https://github.com/sharkdp/bat) to support syntax highlighting (work like [colout](https://nojhan.github.io/colout) and can even replace [LOLcat](https://github.com/busyloop/lolcat)).
- **Menu**: drop down menu that can use **Text field** to get text or be use inside **Text field** as a popup complete menu
  - Can change left/right, multi line prompt that somehow [Starship prompt](https://starship.rs) can support
  - Have all [Fish](https://fishshell.com) and [Elvish](https://elv.sh) cool feature:
    - Advance completion:
      - Can get from:
        - Via script/config or [any completion method that Kakoune's `define-command` command have](https://github.com/mawww/kakoune/blob/master/doc/pages/commands.asciidoc#declaring-new-commands)
        - From man-page
        - File manager/picker (with list integration like `ls`, `exa`, `lsd`, ...)
      - Highlight mentioned items on readline
      - Can preview item
      - Items can change dynamically, real-time
      - Finder mode:
        - Handle case (match case, smart case ...)
        - Regex support (can turn on/off and what type of regex)
      - Usage:
        - Press <kbd>ESC</kbd> on readline to focus on completion, completion key-bind can execute `sh` script (for file manager feature)
        - Press <kbd>:</kbd> or <kbd>;</kbd> (can be re-bind) on completion to focus on back to readline (keep display the file manager)
        - Focus back to readline will auto type the selected item before cursor (can be wraped by `'` or anythings you want):
        ```
        ~/test $ kak 'item1' 'item2' 'item3' █
        ```
  - Can be use as [FZF](https://github.com/junegunn/fzf) or [Rofi](https://github.com/davatorium/rofi) altenetive (Start `yar` in finder mode) with all of those features:
    - [FZF features](https://github.com/junegunn/fzf/blob/master/man/man1/fzf.1#L35)
    - [Skim feature](https://github.com/lotabout/skim#differences-to-fzf)
    - [Rofi features](https://github.com/davatorium/rofi/tree/next/doc)
- **LSP CLI**: [language server protocol](https://microsoft.github.io/language-server-protocol) CLI to integrate with **Text field** or other editor

Here are some demonstration:

```console
~/test $ echo 'foo'
foo

~/test $ kak -help █
            ┌────────┐─────────────────────────────────┐
            │-debug  │ display a help message and quit │
            ┃-help▒▒▒┃─────────────────────────────────┘
            │-version│
            │...     │
            └────────┘
```

```console
~/test $ kak 'src/' 'README.md' █
  .git/         ┌─────────────┐
░░src/░░░░░░░░░░│ 1 │ Hello   │
  LICENSE       │ 2 │ world!  │
▒▒README.md▒▒▒▒▒│ 3 │ ---     │
  test.sh       └─────────────┘
```

```console
~/test $ kak 'README.md' █
find: re█______________ (16/24)
▒▒README.md▒▒▒▒▒┌─────────────┐
  render.sh     │ 1 │ Hello   │
  superencrypt  │ 2 │ world!  │
  bin/reset     │ 3 │ ---     │
  meme/RREEEE   └─────────────┘
```

###### Should take a look at [RustyLine](https://github.com/kkawakam/rustyline), [Prompts](https://github.com/terkelg/prompts) and [Bat's syntaxes-language definitions](https://github.com/sharkdp/bat#adding-new-syntaxes--language-definitions).

## Container
Stand alone [I3/Sway container](https://i3wm.org/docs/userguide.html#_changing_the_container_layout) like [tabbed](https://tools.suckless.org/tabbed) than can be config via [CSS](https://en.wikipedia.org/wiki/CSS):
- Container can be inside container (can emulate workspace)
- Container can be any layout (tabbed, splith/splitv, stacking, [other layout from Awesome WM](https://awesomewm.org/doc/api/libraries/awful.layout.html), ...) via [CSS layout](https://www.w3schools.com/css/css_website_layout.asp)
- Support for title, icon and button from script or use widget system like [EWW](https://github.com/elkowar/eww)
- Because container config with [CSS](https://en.wikipedia.org/wiki/CSS) so it can do gaps, borders, rounded corners and maybe even blur

## Other
- **Bsession**: session manager that is [Abduco](https://www.brain-dump.org/projects/abduco) + [Scroll](https://tools.suckless.org/scroll) + [`bui-terminal`](https://github.com/NNBnh/bui-terminal) + [`scrollback_pager`](https://sw.kovidgoyal.net/kitty/conf.html?highlight=pager#opt-kitty.scrollback_pager)
- Easy mount disk and partitioning like on windows:
  - https://wiki.archlinux.org/index.php/List_of_applications#Mount_tools
  - https://wiki.archlinux.org/index.php/Partitioning#Partitioning_tools
  - https://wiki.archlinux.org/index.php/USB_storage_devices#Auto-mounting_with_udisks
  - https://www.youtube.com/watch?v=deW6wQ6PDYM&t=346 and https://www.reddit.com/r/linuxmemes/comments/lpszxu/of_course_the_highest_ascension_would_be_to_not/