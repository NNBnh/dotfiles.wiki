<h1 align="center">You don't need a files manager</h1>
<p align="center">Yeah, maybe you don't...</p>
<p align="center"><img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/160/twitter/282/card-index-dividers_1f5c2-fe0f.png"></p>

## 💡 About

> A machine without a files manager is too minimal!

Of course everyone have their own different need and workflow. But if you have an satifice shell config and want to utilize it as much as possible. Then maybe you don't need a files manage and instead, you should use your terminal for files managing.

Here is all of files managers uses that I could think of:

> _For the sake of convenience, I will call files and directories as items._

1. Enter a directory location and see it's content.
2. Open files with the right application.
3. Drag and drop items to different applications.
4. Searching for items.
5. Create new items.
6. Copy, cut, link, delete and rename items.
7. Extract and archive items.
8. Check free and used spaces.
9. Open terminal in current directory.

Those are all things that the terminal can do easily:

<br>

## 📂 Enter a directory location and see it's content

.

<br>

## 📄 Open files with the right application

.

<br>

## ✋ Drag and drop items to different applications

Most programs and web apps already have a button to open a file picker, but if you really want it, check out [Dragon](https://github.com/mwh/dragon).

<br>

## 🔎 Searching for items

Use [`find`](https://www.man7.org/linux/man-pages/man1/find.1.html) or [other alternatives](https://wiki.archlinux.org/title/Core_utilities#find_alternatives). Then you could also utilize it with a [fuzzy picker](https://wiki.archlinux.org/title/Fzf). [Alias](https://en.wikipedia.org/wiki/Alias_(command)) it in your shell as `f` for easy access.

<br>

## 🆕 Create new items

To create a new folder, type `mkdir -p folder_name`. [Alias](https://en.wikipedia.org/wiki/Alias_(command)) it in your shell as `mk`, `mkd` or `md` for easy access.

To create a new file, type `touch file_name` or just open it with a text editor, it will automatically be created when you save the file.

<br>

## 📠 Copy, cut, link, delete and rename items

.

<br>

## 📚 Extract and archive items

Use [Patool](http://wummel.github.io/patool) or [other archiving and compression tools](https://wiki.archlinux.org/title/Archiving_and_compression). [Alias](https://en.wikipedia.org/wiki/Alias_(command)) it in your shell for easy access.

<br>

## 💽 Check free and used spaces

Use [`du`](https://www.man7.org/linux/man-pages/man1/du.1.html) or [other disk usage display tools](https://wiki.archlinux.org/title/List_of_applications#Disk_usage_display). If you want this to always visible, add it to your prompt.

<br>

## 📟 Open terminal in current directory

You already in a terminal...