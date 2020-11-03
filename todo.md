<h1 align="center"><code>#TODO</code></h1>
<p align="center">Just do it !!!</p>

## `yar` (yet another readline) or `yap` (yet another prompt)

```
~/test $ echo 'foo'
foo

┌──────────────────┐
│ .git/            │
│ LICENSE          │
│ README.md        │
│ test.sh          │
└──────────────────┘
~/test $ echo 'bar'█
```

Feature:
- Work with any environment (`sh`, **`bash`**, `zsh`, `fish`, `xonsh`, `python`, ...)
- Have all `fish` cool feature (syntax highlighting, advance completion, ...)
- file manager (with list integration)
  - Work with any list (`ls`, `exa`, `lsd`, ...)
  - Highlight mentioned items on readline
  - Usage:
    - Press <kbd>ESC</kbd> on readline to focus on file manager, use file manager key-bind that execute `sh` script
    - Press <kbd>:</kbd> or <kbd>;</kbd> on file manager to focus on back to readline (keep display the file manager)
    - On file manager, the selected item's location will be set to environment variables `$YAR` (item under cursor is count as selected)
    - Focus back to readline will auto type `$YAR` after cursor:

```
~/test $ █ $YAR
```

- Config:
  - Choose environment
  - Choose list program and their flags
  - change environment variables of selected item's location
  - Can remap key-bind on readline and file manager
  - Change mode:
    - Mode 1:
      - list before readline (readline and file manager become one, when press <kbd>Enter</kbd> the list disappears)
    - Mode 2:
      - list when change directory
      - list when working directory have change (can be turned off)

## `terminal-explorer`
`coreutils` alternative. Copy, paste and cut like a GUI file manager.

|`coreutils`|`terminal-explorer`|Explains|
|-|-|-|
|`cp`|`te-copy`|Copy files location to clipboard|
|`mv`|`te-cut`|Copy file's location to clipboard and mark as cut|
|`rm`(`mv`)|`te-cutvi`|cut like the delete function in `vi` (move to trash then cut from trash)|
|`rm`|`te-trash`|Move to trash|
||||
|`cp`|`te-paste`|Copy (or move if mark as cut) files location from clipboard to current working directory|
|`ln`|`te-symlink`|Copy files as symlink|
|`ln`|`te-hardlink`|Copy files as hardlink|

Codes:
- In

```sh
# Functions
copy-location() {
}

mark-cut() {
}

move-to-trash() {
	rsync --recursive --archive -hh --partial --info=stats1 --info=progress2 --modify-window=1 --remove-source-files $@ ${XDG_DATA_HOME:-"$HOME/.local/share"}/Trash/
}


# Start
case $0 in
	'te-copy')  copy-location                          ;;
	'te-cut')   copy-location; mark-cut                ;;
	'te-cutvi') move-to-trash                          ;;
	'te-trash') move-to-trash; copy-location; mark-cut ;;
esac
```

- Out

```sh
# Values
case $0 in
	'te-paste')    action='rsync --recursive --archive -hh --partial --info=stats1 --info=progress2 --modify-window=1' ;;
	'te-symlink')  action='ln --interactive --symbolic' ;;
	'te-hardlink') action='ln --interactive' ;;
esac


# Start
$action $@ $PWD/
```