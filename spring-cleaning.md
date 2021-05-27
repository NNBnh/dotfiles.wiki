<h1 align="center">Spring cleaning your <code>$HOME</code></h1>
<p align="center">Clean as <code>$HOME</code></p>
<p align="center"><a href="https://www.pixiv.net/en/artworks/68363139"><img src="https://blog-imgs-115.fc2.com/p/n/d/pndsndn/koubaibu_azrn_x1atr.png"></a></p>
<p align="center">Artwork by <a href="https://www.pixiv.net/en/users/3605217">いのふとん</a></p>

## 💡 About
> This is the ultimate test of **minimalism**.

After watching the video of  [Luke Smith](https://www.youtube.com/channel/UC2eYFnH61tmytImy1mTYvhA)'s video [Spring Cleaning your Home! (~/, That is...)](https://youtu.be/yy8RoDSdhIQ), i decided to clean up my ugly messy `$HOME` that have over 50 items.

## 🚀 Setup
### 📁 File structure
This is the file structure that we desire:

```console
~/
├─ .cache/       # $XDG_CACHE_HOME
├─ .config/      # $XDG_CONFIG_HOME
├─ .local/
│  ├─ share/     # $XDG_DATA_HOME
│  └─ bin/       # $PATH
│
├─ c/            # Dotfiles ("c" stand for "config")
├─ t/            # This is where i clone git repo, download files and other...
├─ s/            # $BASHER_PACKAGES_PATH (shell script package development)
└─ d/  -> ...    # Symlink to the Data partition ("d" stand for "data")
   ├─ doc/       # Documents and work related
   ├─ media/     # Images and videos then categorize it by topic
   └─ music/     # Music library
```

### 🏷️ Naming
Naming common access directories shooter with no capital letter make it easier to type, you don't have to hold <kbd>Shift</kbd> at the start of press <kbd>Tab</kbd> to quickly extend it with your pinky:

|        Old        |Keypress|   New   |Keypress|
|-------------------|:------:|---------|:------:|
|`Dotfiles`         |    9   |`c`      |    1   |
|`Desktop`          |    8   |`t`      |    1   |
|`Datas`            |    6   |`d`      |    1   |
|`Documents`        |   10   |`d/doc`  |    5   |
|`Images` + `Videos`|    7   |`d/media`|    7   |
|`Musics`           |    7   |`d/music`|    7   |

> *Yes, holding <kbd>Shift</kbd>  is count as a keypress.*

### 🗂️ XDG base directory
From [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html):

> Various specifications specify files and file formats. This specification defines where these files should be looked for by defining one or more base directories relative to which files should be located.

> The XDG Base Directory Specification is based on the following concepts:
> - There is a single base directory relative to which user-specific data files should be written. This directory is defined by the environment variable `$XDG_DATA_HOME`.
> - There is a single base directory relative to which user-specific configuration files should be written. This directory is defined by the environment variable `$XDG_CONFIG_HOME`.
> - There is a single base directory relative to which user-specific non-essential (cached) data should be written. This directory is defined by the environment variable `$XDG_CACHE_HOME`.

This method involves around export environment variables with a separate file [`env`](https://github.com/NNBnh/dots/blob/master/home/.config/env) so the variables will be set on any shell that the system start with:
- First set the [user directories](https://wiki.archlinux.org/index.php/XDG_Base_Directory#User_directories):
  ```sh
  export XDG_CONFIG_HOME="$HOME/.config"
  export XDG_CACHE_HOME="$HOME/.cache"
  export XDG_DATA_HOME="$HOME/.local/share"
  ```
- Then group all these directories into `test`. The reason is that if somehow my system has malware, it usually checks these directories, to counter this I move all these folders to another partition (move data to another partition is very convenient if you often reinstall your OS) then turn `test` into a placeholder:
  ```sh
  export XDG_DESKTOP_DIR="$HOME/test"
  export XDG_DOCUMENTS_DIR="$XDG_DESKTOP_DIR"
  export XDG_DOWNLOAD_DIR="$XDG_DESKTOP_DIR"
  export XDG_MUSIC_DIR="$XDG_DESKTOP_DIR"
  export XDG_PICTURES_DIR="$XDG_DESKTOP_DIR"
  export XDG_PUBLICSHARE_DIR="$XDG_DESKTOP_DIR"
  export XDG_TEMPLATES_DIR="$XDG_DESKTOP_DIR"
  export XDG_VIDEOS_DIR="$XDG_DESKTOP_DIR"
  ```
- Remember to change XDG directories:
  ```sh
  xdg-user-dirs-update --set DESKTOP     "$XDG_DESKTOP_DIR"
  xdg-user-dirs-update --set DOCUMENTS   "$XDG_DOCUMENTS_DIR"
  xdg-user-dirs-update --set DOWNLOAD    "$XDG_DOWNLOAD_DIR"
  xdg-user-dirs-update --set MUSIC       "$XDG_MUSIC_DIR"
  xdg-user-dirs-update --set PICTURES    "$XDG_PICTURES_DIR"
  xdg-user-dirs-update --set PUBLICSHARE "$XDG_PUBLICSHARE_DIR"
  xdg-user-dirs-update --set TEMPLATES   "$XDG_TEMPLATES_DIR"
  xdg-user-dirs-update --set VIDEOS      "$XDG_VIDEOS_DIR"
  ```
- For applications and other just take a look at [this list](https://wiki.archlinux.org/index.php/XDG_Base_Directory#Support) and do as they said:
  ```sh
  export XINITRC="$XDG_CONFIG_HOME/X11/xinitrc"
  export XSERVERRC="$XDG_CONFIG_HOME/X11/xserverrc"
  export ICEAUTHORITY="$XDG_CACHE_HOME/ICEauthority"
  export INPUTRC="$XDG_CONFIG_HOME/readline/inputrc"
  export GNUPGHOME="$XDG_DATA_HOME/gnupg"
  export HISTFILE="$XDG_DATA_HOME/bash/history"
  export CARGO_HOME="$XDG_DATA_HOME/cargo"
  export GTK_RC_FILES="$XDG_CONFIG_HOME/gtk-1.0/gtkrc"
  export GTK2_RC_FILES="$XDG_CONFIG_HOME/gtk-2.0/gtkrc"
  ```
- Sometimes such as `git`, you have to make a directory or a file in the XDG base directory to make it work:
  ```sh
  mkdir $HOME/.config/git && echo '' >> $HOME/.config/git/config
  ```

> *See my [Environment variables](https://github.com/NNBnh/dots/blob/main/home/.config/env/rc) for more information and explanations.*

### Remove junks
Final remove those junks that got left behind:

```sh
rm $HOME/.ICEauthority
rm $HOME/.bash_history
rm $HOME/.bash_logout
rm $HOME/.bash_profile
rm $HOME/.bashrc # Remove if you use other shell
rm $HOME/.inputrc
rm $HOME/.xinitrc
rm $HOME/.xsession
rm $HOME/.xsession-errors
```

Move everything in `Desktop`, `Documents`, `Downloads`, ... to`test`:

```sh
mv --interactive $HOME/Desktop   $HOME/test
mv --interactive $HOME/Documents $HOME/test
mv --interactive $HOME/Downloads $HOME/test
mv --interactive $HOME/Music     $HOME/test
mv --interactive $HOME/Pictures  $HOME/test
mv --interactive $HOME/Public    $HOME/test
mv --interactive $HOME/Templates $HOME/test
mv --interactive $HOME/Videos    $HOME/test
```

> *See my [Setup script](https://github.com/NNBnh/dots/blob/master/setup) for more information and explanations.*

## Result
This is what my `$HOME` directory structure look like:

```console
~/ # 10 items (4 items, 3 XDG, 3 junk)
├─ c/
├─ d/
├─ s/
├─ t/
│
├─ .cache/
├─ .config/
├─ .local/
│
├─ .dbus/         # Hardcoded :(
├─ .mozilla/      # Hardcoded :((
└─ .gnupg/        # TODO/FIXME
```

## 💌 Credits
Special thanks to:
- [XDG Base Directory](https://wiki.archlinux.org/index.php/XDG_Base_Directory) and [XDG user directories](https://wiki.archlinux.org/index.php/XDG_user_directories) from [Arch Linux wiki](https://wiki.archlinux.org)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) by Waldo Bastian, Ryan Lortie and Lennart Poettering
- [Spring Cleaning your Home! (~/, That is...)](https://youtu.be/yy8RoDSdhIQ) by [Luke Smith](https://www.youtube.com/channel/UC2eYFnH61tmytImy1mTYvhA)
- [Declutter Your Home Directory With The XDG Base Directory](https://youtu.be/tnspdGZGEPE) by [Brodie Robertson](https://www.youtube.com/channel/UCld68syR8Wi-GY_n4CaoJGA)
- Artwork [甘味部](https://www.pixiv.net/en/artworks/68363139) by [いのふとん](https://www.pixiv.net/en/users/3605217) ([here is the pixel perfect version](http://pndsndn.blog79.fc2.com/blog-entry-207.html))