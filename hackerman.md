<h1 align="center">Become a <i>Hackerman</i></h1>
<p align="center"><code>4E67 20 4E68 20 426E68</code></p>
<p align="center"><a href="https://knowyourmeme.com/memes/hackerman"><img width="50%" src="https://i.kym-cdn.com/photos/images/newsfeed/001/176/251/4d7.png"></a></p>
<h6 align="center">Artwork from <a href="https://knowyourmeme.com/memes/hackerman">this</a></h6>

## About
I am a fan of the hacker religion, my *p01iTIc4l st4Ndp0INt* is very similar to this quote i copy from the internet:

> It’s less about technology for me, and more about religion (on hacking).

This is a tour through my [*Hackerman* script](https://github.com/NNBnh/dots/blob/master/home/.local/bin/hackerman):

## Contents
- [About](#about)
- [Contents](#contents)
- [Usage](#usage)
  - [Curl](#curl)
  - [Advance](#advance)
  - [Effect](#effect)
- [Honorable Mention](#honorable-mention)

## Usage

```
hackerman [PRINT|ADVANCE] (EFFECT1) (EFFECT2) ...
```

### Curl
|Package|Alternative packages|Description|
|-|-|-|
|[`curl`](https://curl.haxx.se)|[`wget`](https://www.gnu.org/software/wget)|Get information from the internet|

|Name|Command|Address|Description|
|-|-|-|-|
|IP|`i\|ip`|`ifconfig.me`|Get IP address|
|Currency|`c\|currency\|money`|`rate.sx`|Cryptocurrency exchange|
|Currency rate|`r\|rate`|`rate.sx/btc`|Cryptocurrency exchange rate (Bitcoin)|
|Weather|`w\|weather`|`wttr.in`|[Weather forecast](https://github.com/chubin/wttr.in)|
|Weather|`2\|weather2`|`V2.wttr.in`|[Weather forecast 2](https://github.com/chubin/wttr.in#data-rich-output-format-v2)|
|Attack|`a\|attack`|`http://bit.ly/10hA8iC` or `https://raw.githubusercontent.com/keroserene/rickrollrc/master/roll.sh`|Print the [Rick roll](https://github.com/keroserene/rickrollrc) command to copy|
|Hack|`h\|hack`|`tty.zone`...|[WOPR](https://github.com/yaronn/wopr)|

### Advance
|Name|Command|Package|Alternative packages|Description|
|-|-|-|-|-|
|Matrix|`M\|matrix`|[`cmatrix`](https://github.com/abishekvashok/cmatrix)|[`unimatrix`](https://github.com/will8211/unimatrix)|Mimic the famous scene from "The Matrix"|
|System monitor|`I\|info\|system`|[`glances`](https://nicolargo.github.io/glances)|[`gotop`](https://github.com/xxxserxxx/gotop),[`htop`](https://htop.dev),...|Info, table, number ...|
|[Rick roll](https://github.com/keroserene/rickrollrc)|`R\|run\|rick`|[`curl`](https://curl.haxx.se),[`bash`](https://www.gnu.org/software/bash)|[`wget`](https://www.gnu.org/software/wget)|[Rick roll](https://github.com/keroserene/rickrollrc) play in terminal >:)|
|Sneakers|`S\|sneakers`|[`nms`](https://github.com/bartobri/no-more-secrets)||Mimic the famous scene from "Sneakers"|
|MapSCII|`A\|map`|[`telnet`](https://en.wikipedia.org/wiki/Telnet)||View world map with [MapSCII](https://github.com/rastapasta/mapscii)|

> **CMatrix**
>
> CMatrix is based on the screensaver from The Matrix website. It shows text
> flying in and out in a terminal like as seen in "The Matrix" movie. It can
> scroll lines all at the same rate or asynchronously and at a user-defined
> speed.
>
> ![CMatrix](https://raw.githubusercontent.com/abishekvashok/cmatrix/master/data/img/capture_orig.gif)

- **System monitor**:

> ![Glances](https://raw.githubusercontent.com/nicolargo/glances/develop/docs/_static/glances-summary.png)

- **Rick roll**:

> **rickrollrc**
>
> Bash script which [rickrolls](http://en.wikipedia.org/wiki/Rickrolling) your
> terminal by playing Rick Astley’s “Never Gonna Give You Up” with ANSI 256-color
> coded UTF-8 characters + audio (if available).
>
> ![Rickroll in XTerm](http://i.imgur.com/ZAsQWtP.png)
> ![Rickroll in Mac](http://i.imgur.com/yDLaZna.png)

- **Sneakers**:

> Included in this project is a program called `sneakers` that recreates
> what we see in the above movie clip. Note that this program requires the
> user to select one of the menu options before it terminates.
>
> ![Sneakers](http://www.brianbarto.info/extern/images/nms/sneakers.gif)

### Effect
|Name|Command|Package|Description|
|-|-|-|-|
|Rainbow|`r\|l\|rainbow\|lolcat`|[`lolcat`](https://github.com/busyloop/lolcat)|Make output rainbow|
|Decrypt|`d\|n\|decrypt\|nms`|[`nms`](https://github.com/bartobri/no-more-secrets)|Decrypting output|

- **Rainbow**:

> **Rainbows and unicorns!**
>
> ![LOLcat](https://github.com/busyloop/lolcat/raw/master/ass/screenshot.png)

- **Decrypt**:

> **No More Secrets**
>
> This project provides a command line tool called `nms` that recreates the
> famous data decryption effect seen on screen in the 1992 hacker movie Sneakers.
> For reference, you can see this effect at 0:35 in [this movie clip](https://www.youtube.com/watch?v=F5bAa6gFvLs&t=35).
>
> This command works on piped data. Pipe any ASCII or UTF-8 text to `nms`,
> and it will apply the Hollywood effect, initially showing encrypted data,
> then starting a decryption sequence to reveal the original plain-text characters.
>
> ![NMS](http://www.brianbarto.info/extern/images/nms/nms.gif)

## Honorable Mention

- [Awesome console services](https://github.com/chubin/awesome-console-services):

> [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
>
> A curated list of awesome console services (reachable via HTTP, HTTPS and other network protocols).
> Structured data of the list (kept in sync) is in [structured.yaml](structured.yaml).

- [Genact](https://github.com/svenstaro/genact):

> **Pretend to be busy or waiting for your computer when you should actually be doing real work!** Impress people with your insane multitasking skills. Just open a few instances of `genact` and watch the show. `genact` has multiple scenes that pretend to be doing something exciting or useful when in reality nothing is happening at all.
>
> ![CC](https://raw.githubusercontent.com/svenstaro/genact/master/gifs/cc.gif)
>
> ![Memdump](https://raw.githubusercontent.com/svenstaro/genact/master/gifs/memdump.gif)
>
> ![Cargo](https://raw.githubusercontent.com/svenstaro/genact/master/gifs/cargo.gif)

- [eDEX-UI](https://github.com/GitSquared/edex-ui):

> A cross-platform, customizable science fiction terminal emulator with advanced monitoring & touchscreen support.
>
> ![eDEX-UI](https://raw.githubusercontent.com/GitSquared/edex-ui/master/media/screenshot_default.png)

- [Cool-retro-term](https://github.com/Swordfish90/cool-retro-term):

> cool-retro-term is a terminal emulator which mimics the look and feel of the old cathode tube screens.
> It has been designed to be eye-candy, customizable, and reasonably lightweight.
>
> |> Default Amber|C:\ IBM DOS|$ Default Green|
> |---|---|---|
> |![Default Amber Cool Retro Term](https://user-images.githubusercontent.com/121322/32070717-16708784-ba42-11e7-8572-a8fcc10d7f7d.gif)|![IBM > DOS](https://user-images.githubusercontent.com/121322/32070716-16567e5c-ba42-11e7-9e64-ba96dfe9b64d.gif)|![Default Green Cool Retro > Term](https://user-images.githubusercontent.com/121322/32070715-163a1c94-ba42-11e7-80bb-41fbf10fc634.gif)|