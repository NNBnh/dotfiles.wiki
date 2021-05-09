<h1 align="center"><code>#TODO</code></h1>
<p align="center">List of things that i what to make</p>

## Contents
- [Contents](#contents)
- [Todo](#todo)
  - [Editor](#editor)
  - [Container](#container)
  - [Other](#other)
- [Abandoned](#abandoned)
  - [Backpack](#backpack)

## Todo
### Editor
- **Text field**: [XI](https://xi-editor.io) frontend
  - Have all [Kakoune](http://kakoune.org) cool feature (or be a [Kakoune](http://kakoune.org) remake)
  - Use [I-beam cursor base selection/interaction](https://vi.stackexchange.com/questions/12607/extend-visual-selection-til-the-last-character-on-the-line-excluding-the-new-li/18571#18571)
- **ANSI-UI**: CLI tool that add colors to a text stream like [colout](https://nojhan.github.io/colout) or [BAT](https://github.com/sharkdp/bat) to support syntax highlighting (work like [colout](https://nojhan.github.io/colout) and can even replace [LOLcat](https://github.com/busyloop/lolcat)).
- **Menu**: drop down menu that can use **Text field** to get text or be use inside **Text field** as a popup complete menu
  - Have all [Fish](https://fishshell.com) and [Elvish](https://elv.sh) cool feature:
    - Advance completion:
      - Can get from:
        - Via script/config or [any completion method that Kakoune's `define-command` command have](https://github.com/mawww/kakoune/blob/master/doc/pages/commands.asciidoc#declaring-new-commands)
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

> *Should take a look at [RustyLine](https://github.com/kkawakam/rustyline), [Prompts](https://github.com/terkelg/prompts) and [Bat's syntaxes-language definitions](https://github.com/sharkdp/bat#adding-new-syntaxes--language-definitions).*

### Container
Stand alone [I3/Sway container](https://i3wm.org/docs/userguide.html#_changing_the_container_layout) like [tabbed](https://tools.suckless.org/tabbed) than can be config via [CSS](https://en.wikipedia.org/wiki/CSS):
- Container can be inside container (can emulate workspace)
- Container can be any layout (tabbed, splith/splitv, stacking, [other layout from Awesome WM](https://awesomewm.org/doc/api/libraries/awful.layout.html), ...) via [CSS layout](https://www.w3schools.com/css/css_website_layout.asp)
- Support for title, icon and button from script or use widget system like [EWW](https://github.com/elkowar/eww)
- Because container config with [CSS](https://en.wikipedia.org/wiki/CSS) so it can do gaps, borders, rounded corners and maybe even blur

### Other
- **Bsession**: session manager that is [Abduco](https://www.brain-dump.org/projects/abduco) + [Scroll](https://tools.suckless.org/scroll) + [`bui-terminal`](https://github.com/NNBnh/bui-terminal) + [`scrollback_pager`](https://sw.kovidgoyal.net/kitty/conf.html?highlight=pager#opt-kitty.scrollback_pager)
- Easy mount disk and partitioning like on windows:
  - https://wiki.archlinux.org/index.php/List_of_applications#Mount_tools
  - https://wiki.archlinux.org/index.php/Partitioning#Partitioning_tools
  - https://wiki.archlinux.org/index.php/USB_storage_devices#Auto-mounting_with_udisks
  - https://www.youtube.com/watch?v=deW6wQ6PDYM&t=346 and https://www.reddit.com/r/linuxmemes/comments/lpszxu/of_course_the_highest_ascension_would_be_to_not/

## Abandoned
### Backpack
> *Backpack is obsoleted by [Nix package manager](https://nixos.org)*

A "all for one" package manager, a package manager wrapper that works on any distro that finds and matches an exact package between the package manager using [Repology](https://repology.org).

Example:

```sh
bpack install godot
```

|Package manager                                                 |What it's actually run     |
|----------------------------------------------------------------|---------------------------|
|[APT](https://wiki.debian.org/Apt)                              |`apt install godot3`       |
|[AUR](https://wiki.archlinux.org/index.php/Arch_User_Repository)|`yay -Sy godot-bin`        |
|[XBPS](https://docs.voidlinux.org/xbps/index.html)              |`xbps-install --sync godot`|