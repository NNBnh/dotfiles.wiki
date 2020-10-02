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
~/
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
- [Artwork](https://www.pixiv.net/en/artworks/68363139) by [いのふとん](https://www.pixiv.net/en/users/3605217)
- by