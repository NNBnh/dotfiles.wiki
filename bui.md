<h1 align="center"><i>BUI</i></h1>
<p align="center">UI and colors management that <i>SuperB</i></p>
<p align="center"><a href="http://pndsndn.blog79.fc2.com/blog-entry-207.html"><img src="https://blog-imgs-132.fc2.com/p/n/d/pndsndn/nyaberin.gif"></a></p>
<h6 align="center">Artwork by <a href="https://www.pixiv.net/en/users/3605217">いのふとん</a></h6>

## About
***BUI*** is a UI and colors management method that export the colors hex through environment variables so any program that can read environment variables can used it.

## Contents
- [About](#about)
- [Contents](#contents)
- [Setup](#setup)

## Setup

UI:

|Value|Description|
|-|-|
|`BUI_CURSOR`||
|`BUI_OPACITY`||


Colors:

```
BUI_COLOR_BLACK
BUI_COLOR_GRAY
BUI_COLOR_GREY
BUI_COLOR_WHITE
BUI_COLOR_BROWN
BUI_COLOR_RED
BUI_COLOR_ORANGE
BUI_COLOR_YELLOW
BUI_COLOR_LIME
BUI_COLOR_GREEN
BUI_COLOR_TEAR
BUI_COLOR_CYAN
BUI_COLOR_BLUE
BUI_COLOR_PURPLE
BUI_COLOR_MAGENTA
BUI_COLOR_PINK
```

Elements:

|Value|Description|
|-|-|
|`BUI_COLOR_MAIN`||
|`BUI_COLOR_MAIN_ALT`||
|`BUI_COLOR_FOREGROUND`||
|`BUI_COLOR_BACKGROUND`||
|`BUI_COLOR_FOREGROUND_ALT`||
|`BUI_COLOR_BACKGROUND_ALT`||
|`BUI_COLOR_CURSOR`||
|`BUI_COLOR_CURSOR_ALT`||
|`BUI_COLOR_SELECTION`||

Base16:

|Value|Default|
|-|-|
|`BUI_COLOR_BASE00`|![Base00](https://placehold.it/64x24/181818?text=+)|
|`BUI_COLOR_BASE01`|![Base01](https://placehold.it/64x24/282828?text=+)|
|`BUI_COLOR_BASE02`|![Base02](https://placehold.it/64x24/383838?text=+)|
|`BUI_COLOR_BASE03`|![Base03](https://placehold.it/64x24/585858?text=+)|
|`BUI_COLOR_BASE04`|![Base04](https://placehold.it/64x24/B8B8B8?text=+)|
|`BUI_COLOR_BASE05`|![Base05](https://placehold.it/64x24/D8D8D8?text=+)|
|`BUI_COLOR_BASE06`|![Base06](https://placehold.it/64x24/E8E8E8?text=+)|
|`BUI_COLOR_BASE07`|![Base07](https://placehold.it/64x24/F8F8F8?text=+)|
|`BUI_COLOR_BASE08`|![Base08](https://placehold.it/64x24/AB4642?text=+)|
|`BUI_COLOR_BASE09`|![Base09](https://placehold.it/64x24/DC9656?text=+)|
|`BUI_COLOR_BASE0A`|![Base0A](https://placehold.it/64x24/F7CA88?text=+)|
|`BUI_COLOR_BASE0B`|![Base0B](https://placehold.it/64x24/A1B56C?text=+)|
|`BUI_COLOR_BASE0C`|![Base0C](https://placehold.it/64x24/86C1B9?text=+)|
|`BUI_COLOR_BASE0D`|![Base0D](https://placehold.it/64x24/7CAFC2?text=+)|
|`BUI_COLOR_BASE0E`|![Base0E](https://placehold.it/64x24/BA8BAF?text=+)|
|`BUI_COLOR_BASE0F`|![Base0F](https://placehold.it/64x24/A16946?text=+)|


Terminal:

|Value|Name|Default|
|-|-|-|
|`BUI_COLOR_TERMINAL0`|``|![](https://placehold.it/64x24/?text=+)|
|`BUI_COLOR_TERMINAL1`|``|![](https://placehold.it/64x24/?text=+)|
|`BUI_COLOR_TERMINAL2`|``|![](https://placehold.it/64x24/?text=+)|
|`BUI_COLOR_TERMINAL3`|``|![](https://placehold.it/64x24/?text=+)|
|`BUI_COLOR_TERMINAL4`|``|![](https://placehold.it/64x24/?text=+)|
|`BUI_COLOR_TERMINAL5`|``|![](https://placehold.it/64x24/?text=+)|
|`BUI_COLOR_TERMINAL6
BUI_COLOR_TERMINAL7
BUI_COLOR_TERMINAL8
BUI_COLOR_TERMINAL9
BUI_COLOR_TERMINAL10
BUI_COLOR_TERMINAL11
BUI_COLOR_TERMINAL12
BUI_COLOR_TERMINAL13
BUI_COLOR_TERMINAL14
BUI_COLOR_TERMINAL15


E.g:

```sh
export BUI_CURSOR="block"
export BUI_OPACITY="0.8"

export BUI_COLOR_DARK="#181818"
export BUI_COLOR_DARK_ALT="#282828"
export BUI_COLOR_BLACK="#383838"
export BUI_COLOR_GRAY="#585858"
export BUI_COLOR_GREY="#B8B8B8"
export BUI_COLOR_WHITE="#D8D8D8"
export BUI_COLOR_LIGHT_ALT="#E8E8E8"
export BUI_COLOR_LIGHT="#F8F8F8"
export BUI_COLOR_BROWN="#A16946"
export BUI_COLOR_RED="#AB4642"
export BUI_COLOR_ORANGE="#DC9656"
export BUI_COLOR_YELLOW="#F7CA88"
export BUI_COLOR_LIME="#A1B56C"
export BUI_COLOR_CYAN="#86C1B9"
export BUI_COLOR_BLUE="#7CAFC2"
export BUI_COLOR_MAGENTA="#BA8BAF"

### Environment
export BUI_COLOR_MAIN="$BUI_COLOR_YELLOW"
export BUI_COLOR_MAIN_ALT="$BUI_COLOR_GREY"
export BUI_COLOR_FOREGROUND="$BUI_COLOR_WHITE"
export BUI_COLOR_BACKGROUND="$BUI_COLOR_DARK"
export BUI_COLOR_FOREGROUND_ALT="$BUI_COLOR_GRAY"
export BUI_COLOR_BACKGROUND_ALT="$BUI_COLOR_DARK_ALT"
export BUI_COLOR_CURSOR="$BUI_COLOR_MAIN"
export BUI_COLOR_CURSOR_ALT="$BUI_COLOR_MAIN_ALT"
export BUI_COLOR_SELECTION="$BUI_COLOR_GRAY"

### Base16
export BUI_COLOR_BASE00="$BUI_COLOR_DARK"
export BUI_COLOR_BASE01="$BUI_COLOR_DARK_ALT"
export BUI_COLOR_BASE02="$BUI_COLOR_BLACK"
export BUI_COLOR_BASE03="$BUI_COLOR_GRAY"
export BUI_COLOR_BASE04="$BUI_COLOR_GREY"
export BUI_COLOR_BASE05="$BUI_COLOR_WHITE"
export BUI_COLOR_BASE06="$BUI_COLOR_LIGHT_ALT"
export BUI_COLOR_BASE07="$BUI_COLOR_LIGHT"
export BUI_COLOR_BASE08="$BUI_COLOR_RED"
export BUI_COLOR_BASE09="$BUI_COLOR_ORANGE"
export BUI_COLOR_BASE0A="$BUI_COLOR_YELLOW"
export BUI_COLOR_BASE0B="$BUI_COLOR_LIME"
export BUI_COLOR_BASE0C="$BUI_COLOR_CYAN"
export BUI_COLOR_BASE0D="$BUI_COLOR_BLUE"
export BUI_COLOR_BASE0E="$BUI_COLOR_MAGENTA"
export BUI_COLOR_BASE0F="$BUI_COLOR_BROWN"

### Terminal
export BUI_COLOR_TERMINAL0="$BUI_COLOR_DARK_ALT"
export BUI_COLOR_TERMINAL1="$BUI_COLOR_RED"
export BUI_COLOR_TERMINAL2="$BUI_COLOR_LIME"
export BUI_COLOR_TERMINAL3="$BUI_COLOR_YELLOW"
export BUI_COLOR_TERMINAL4="$BUI_COLOR_BLUE"
export BUI_COLOR_TERMINAL5="$BUI_COLOR_MAGENTA"
export BUI_COLOR_TERMINAL6="$BUI_COLOR_CYAN"
export BUI_COLOR_TERMINAL7="$BUI_COLOR_GREY"
export BUI_COLOR_TERMINAL8="$BUI_COLOR_GRAY"
export BUI_COLOR_TERMINAL9="$BUI_COLOR_RED"
export BUI_COLOR_TERMINAL10="$BUI_COLOR_LIME"
export BUI_COLOR_TERMINAL11="$BUI_COLOR_YELLOW"
export BUI_COLOR_TERMINAL12="$BUI_COLOR_BLUE"
export BUI_COLOR_TERMINAL13="$BUI_COLOR_MAGENTA"
export BUI_COLOR_TERMINAL14="$BUI_COLOR_CYAN"
export BUI_COLOR_TERMINAL15="$BUI_COLOR_LIGHT_ALT"
```

###### See my [Environment variables](https://github.com/NNBnh/dots/blob/master/home/.config/env) for more information and explanations.