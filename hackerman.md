<h1 align="center">Become a <i>Hackerman</i></h1>
<p align="center"><code>4E67 20 4E68 20 426E68</code></p>
<p align="center"><a href="https://www.pixiv.net/en/artworks/68363139"><img width="50%" src="https://i.kym-cdn.com/photos/images/newsfeed/001/176/251/4d7.png"></a></p>
<h6 align="center">Artwork from <a href="https://knowyourmeme.com/memes/hackerman">this</a></h6>

## About
I am a fan of the hacker religion, my political standpoint is very similar to this quote i copy from the internet:

> It’s less about technology for me, and more about religion (on hacking).

This is a tour through my [*Hackerman* script](https://github.com/NNBnh/dots/blob/master/home/.local/bin/hackerman):

## Contents
- [About](#about)
- [Contents](#contents)
- [Usage](#usage)
  - [Print](#naming)
  - [Advance](#advance)
  - [Effect](#effect)

## Usage

```
hackerman [PRINT|ADVANCE] (EFFECT1) (EFFECT2) ...
```

### Print
|Name|Package|Alternative packages|Description|
|-|-|-|-|
|Figlet|[`figlet`](http://www.figlet.org)|[`toilet`](https://github.com/cacalabs/toilet)||
|Unicode arts||||
|Curl|[`curl`](https://curl.haxx.se)|[`wget`](https://www.gnu.org/software/wget)||

### Advance
|Name|Command|Package|Alternative packages|Description|
|-|-|-|-|-|
|Matrix|`m\|matrix`|[`cmatrix`](https://github.com/abishekvashok/cmatrix)|[`unimatrix`](https://github.com/will8211/unimatrix)|Mimic the famous scene from "The Matrix"|
|System monitor|`i\|info\|system`|[`glances`](https://nicolargo.github.io/glances)|[`gotop`](https://github.com/xxxserxxx/gotop),[`htop`](https://htop.dev),...|Info, table, number ...|
|[Rick roll](https://github.com/keroserene/rickrollrc)|`r\|run\|rick`|[`curl`](https://curl.haxx.se),[`bash`](https://www.gnu.org/software/bash)|[`wget`](https://www.gnu.org/software/wget)|[Rick roll](https://github.com/keroserene/rickrollrc) play in terminal >:)|
|Sneakers|`S\|sneakers`|[`nms`](https://github.com/bartobri/no-more-secrets)||Mimic the famous scene from "Sneakers"|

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

###### See my [*Hackerman* script](https://github.com/NNBnh/dots/blob/master/home/.local/bin/hackerman) for more information and explanations.