<h1 align="center">Spring cleaning your <code>$HOME</code></h1>
<p align="center">Clean as <code>$HOME</code></p>
<p align="center"><a href="https://www.pixiv.net/en/artworks/68363139"><img src="https://blog-imgs-115.fc2.com/p/n/d/pndsndn/koubaibu_azrn_x1atr.png"></a></p>
<h6 align="center">Artwork by <a href="https://www.pixiv.net/en/users/3605217">いのふとん</a></h6>

## About

## Contents
* [About](#about)
* [Contents](#contents)
* [Setup](#setup)
* [Result](#eesult)
* [Credit](#credit)

## Setup
[Environment variables](https://github.com/NNBnh/dots/blob/master/home/.config/env)

[Setup script](https://github.com/NNBnh/dots/blob/master/bootstrap/setup#L40)

```sh
mkdir $HOME/.config/git && echo '' >> $HOME/.config/git/config
```

## Result
This is what my `$HOME` directory structure look like:

```
~/              # 10 items (6 items + 4 junk)
├─ .cache/      # XDG_CACHE_HOME
├─ .config/     # XDG_CONFIG_HOME
├─ .local/      # 
│  ├─ bin       # PATH, store script files
│  └─ share     # XDG_DATA_HOME
│
├─ data/ -> ... # Symlink to the Datas partition
│  ├─ doc       # Documents and work related
│  ├─ media     # Images and videos then categorize it by topic
│  └─ music     # Music library
├─ dots/        # Dotfiles
├─ test/        # This is where i clone git repo, download files and other...
│
├─ .dbus/       # Hardcoded
├─ .mozilla/    # Hardcoded
├─ .gnupg/      # TODO/FIXME
└─ .Xauthority  # TODO/FIXME
```

## Credit
Special thanks to:
- [XDG Base Directory](https://wiki.archlinux.org/index.php/XDG_Base_Directory) and [XDG user directories](https://wiki.archlinux.org/index.php/XDG_user_directories) from [Arch Linux wiki](https://wiki.archlinux.org)
- [Spring Cleaning your Home! (~/, That is...)](https://youtu.be/yy8RoDSdhIQ) by [Luke Smith](https://www.youtube.com/channel/UC2eYFnH61tmytImy1mTYvhA)
- [Declutter Your Home Directory With The XDG Base Directory](https://youtu.be/tnspdGZGEPE) by [Brodie Robertson](https://www.youtube.com/channel/UCld68syR8Wi-GY_n4CaoJGA)
- Artwork [甘味部](https://www.pixiv.net/en/artworks/68363139) by [いのふとん](https://www.pixiv.net/en/users/3605217) ([here is the pixel perfect version](http://pndsndn.blog79.fc2.com/blog-entry-207.html))