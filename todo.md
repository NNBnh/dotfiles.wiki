|`coreutils`|`terminal-explorer`|Explains|
|-|-|-|
|`cp`|`te-copy`|Copy files location to clipboard|
|`mv`|`te-cut`|Copy files location to clipboard and mark as cut|
|`rm`(`mv`)|`te-cutvi`|cut like the delete function in `vi` (move to trash then cut from trash)|
|`rm`|`te-trash`|Move to trash|
||||
|`cp`|`te-paste`|Copy (or move if mark as cut) files location from clipboard to current working directory|
|`ln`|`te-symlink`|Copy files as symlink|
|`ln`|`te-hardlink`|Copy files as hardlink|

### In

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

### Out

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