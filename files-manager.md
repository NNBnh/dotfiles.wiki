<h1 align="center">You don't need a files manager</h1>
<p align="center">Yeah, maybe you don't...</p>
<p align="center"><img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/160/twitter/282/card-index-dividers_1f5c2-fe0f.png"></p>

## 💡 About

> A machine without a files manager is too minimal!

Of course everyone have their own different need and workflow. But if you have an satifice shell config and want to utilize it as much as possible. Then maybe you don't need a files manage and instead, you should use your terminal for files managing.

Here is all of files managers uses that I could think of:

> _For the sake of convenience, I will call files and directories as items._

1. Enter a directory location.
2. See a directory's content.
3. Drag and drop items to different applications.
4. Searching for items.
5. Create new items.
6. Copy, cut, link, delete and rename items.
7. Extract and archive items.
8. Check free and used spaces.
9. Open terminal in current directory.

Those are all things that the terminal can easily do:

<br>

## 📂 Enter a directory location

To enter a directory, type `cd path/to/dir`. But if your shell support [implicit directory change](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Implicit_directory_change), enable it if it isn't already so you can enter a path just by typing it out.

You could also utilize it with a [fuzzy picker](https://wiki.archlinux.org/title/Fzf) ([example](https://github.com/NNBnh/dots/blob/9f8139add78b159552b0ef3bab9b3e8aceaf62d6/home/.local/bin/bfm)).

<br>

## 👀 See a directory's content

Use [`ls`](https://www.man7.org/linux/man-pages/man1/ls.1.html) or [other alternatives](https://wiki.archlinux.org/title/Core_utilities#ls_alternatives). Alias it in your shell as `.` for easy access.

You could alias `cd` and `ls` to the same command to quickly view a directory's contents. But if your shell have a hook/event system, it's best to set it automatically `ls` every time you change your directory. Here is an example for [Xonsh](https://xon.sh):

```xonsh
@events.on_chdir
def auto_ls(olddir, newdir, **kw):
	ls
```

<br>

## ✋ Drag and drop items to different applications

Most programs and web apps already have a button to open a file picker, but if you really want it, check out [Dragon](https://github.com/mwh/dragon).

<br>

## 🔎 Searching for items

Use [`find`](https://www.man7.org/linux/man-pages/man1/find.1.html) or [other alternatives](https://wiki.archlinux.org/title/Core_utilities#find_alternatives). Then you could also utilize it with a [fuzzy picker](https://wiki.archlinux.org/title/Fzf). Alias it in your shell as `f` for easy access.

<br>

## 🆕 Create new items

To create a new directory, type `mkdir -p dir_name`. Alias it in your shell as `mk`, `mkd` or `md` for easy access.

To create a new file, type `touch file_name` or just open it with a text editor, it will automatically be created when you save the file.

<br>

## 📠 Copy, cut, link, delete and rename items

- To copy items, use [`cp -r`](https://www.man7.org/linux/man-pages/man1/cp.1.html).
- To cut and rename, use [`mv`](https://www.man7.org/linux/man-pages/man1/mv.1.html) (rename file by `mv file_with_old_name file_with_new_name`).
- To link items, use [`ln -s`](https://www.man7.org/linux/man-pages/man1/ln.1.html).
- To delete items, use [`rm -rf`](https://www.man7.org/linux/man-pages/man1/rm.1.html) or [trash-cli](https://github.com/andreafrancia/trash-cli).

If you want to select some items, `cd` to a new path, then copy/cut/link items to current directory. Add this to your shell config:

<details>
<summary>For Bash</summary>

```bash
s() {
    SELECTION=()

    for path in "$@"; do
        SELECTION+=("$(readlink -f "$path")")
    done
}

mv()  { if [ "$#" -eq '0' ]; then command mv    "${SELECTION[@]}" .; else command mv    "$@"; fi }
cp()  { if [ "$#" -eq '0' ]; then command cp -r "${SELECTION[@]}" .; else command cp -r "$@"; fi }
ln()  { if [ "$#" -eq '0' ]; then command ln -s "${SELECTION[@]}" .; else command ln -s "$@"; fi }
hln() { if [ "$#" -eq '0' ]; then command ln    "${SELECTION[@]}" .; else command ln    "$@"; fi }
```

</details>

<details>
<summary>For Zsh</summary>

```zsh
s() {
    SELECTION=()

    for ((i = 1; i <= $#; ++i)); do
        SELECTION+=("$(readlink -f "$argv[i]")")
    done
}

mv()  { if [ "$#" -eq '0' ]; then command mv    "${SELECTION[@]}" .; else command mv    "$@"; fi }
cp()  { if [ "$#" -eq '0' ]; then command cp -r "${SELECTION[@]}" .; else command cp -r "$@"; fi }
ln()  { if [ "$#" -eq '0' ]; then command ln -s "${SELECTION[@]}" .; else command ln -s "$@"; fi }
hln() { if [ "$#" -eq '0' ]; then command ln    "${SELECTION[@]}" .; else command ln    "$@"; fi }
```

</details>

<details>
<summary>For Xonsh</summary>

```xonsh
$SELECTION = None

def set_file_select(paths):
	$SELECTION = [os.path.abspath(path) for path in paths]

aliases["s"]   = lambda args: set_file_select(args)

aliases["mv"]  = lambda args: execx("mv @($SELECTION) ."   ) if not args else execx("mv "    + " ".join(args))
aliases["cp"]  = lambda args: execx("cp -r @($SELECTION) .") if not args else execx("cp -r " + " ".join(args))
aliases["ln"]  = lambda args: execx("ln -s @($SELECTION) .") if not args else execx("ln -s " + " ".join(args))
aliases["hln"] = lambda args: execx("ln    @($SELECTION) .") if not args else execx("ln -s " + " ".join(args))
```

</details>

Now you can mark items as _selected_ by `s item1 item2 ...`, `cd` to a new path then simply type `cp`, `mv` or `ln` with no arguments, it will do the jobs. Of course you can still use those commands normally.

Also check out [`edir`](https://github.com/bulletmark/edir) if you want to bulk rename, delete and copy items.

<br>

## 📚 Extract and archive items

Use [Patool](http://wummel.github.io/patool) or [other archiving and compression tools](https://wiki.archlinux.org/title/Archiving_and_compression). Alias it in your shell for easy access.

<br>

## 💽 Check free and used spaces

Use [`du`](https://www.man7.org/linux/man-pages/man1/du.1.html) or [other disk usage display tools](https://wiki.archlinux.org/title/List_of_applications#Disk_usage_display). If you want this to always visible, add it to your prompt.

<br>

## 📟 Open terminal in current directory

You already in a terminal...

<br>

## 💌 Credits

Special thanks to:
- [**Kazoku**](https://github.com/K4zoku) for help me with [the selection config for Bash/Zsh](https://github.com/NNBnh/dots/wiki/files-manager#-copy-cut-link-delete-and-rename-items).