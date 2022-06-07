<h1 align="center">Keyboard design</h1>
<p align="center">All thought about keyboard and input device</p>
<p align="center"><img width="50%" src="https://user-images.githubusercontent.com/43980777/164251702-809f5668-f35c-4f63-bcb6-063a25d1981b.png"></p></p>
<p align="center">Image from <a href="https://evantravers.com/articles/2022/04/19/review-corne-ish-zen">Corne-ish Zen Review</a> by <a href="https://evantravers.com/about-me">Evan</a></p>

## 💡 About

This is a quick tour on my keyboard design, pointer method and WM workflow.

## 📐 Design

<blockquote>
<details>
<summary><i>My old prefer keyboard and layout</i></summary>
<br>

I used to think that a [4x6 Dactyl-ManuForm keyboard](https://config.qmk.fm/#/handwired/dactyl_manuform/4x6/LAYOUT) have the lowest keys count that I can use without sacrificing convenient. This is how I design my old keyboard layout:

<p align="center"><img src="https://user-images.githubusercontent.com/43980777/148745690-cc53e93c-8375-441f-9416-62c71012b894.png"></p>
<p align="center"><a href="http://www.keyboard-layout-editor.com/#/gists/9753776b4fbc6e9f7c534c40b880d062">Keyboard layout editor file</a>

**🔡 Default layer**

All character and symbol keys are available on the default layer, this is important for programer who use those key frequently.<br>
The <kbd>-</kbd>, <kbd>=</kbd> keys group are [used very frequently](http://xahlee.info/comp/computer_language_char_distribution.html) therefore they deserve to be on the thumb cluster.

Speaking of thumb cluster:
  - All Mods key are now on the thumb cluster to avoid [RSI pinky problem](https://en.wikipedia.org/wiki/Repetitive_strain_injury "Repetitive Strain Injury").
  - Two <kbd>Space</kbd> keys on both side to improve accessibility for drawing with tablet, gaming or for left-hand users.
  - <kbd>Backspace</kbd> and </kbd>Delete</kbd> keys are placed symmetrically on both side, make it easy to delete back and fore.
  - </kbd>Escape</kbd> and <kbd>Enter</kbd> are also here, But the <kbd>Tab</kbd> key is not so user could <kbd>Alt</kbd> + <kbd>Tab</kbd> without moving their hand out of the home row.

The <kbd>SYS=</kbd>, <kbd>SYS-</kbd> and <kbd>SYS+</kbd> keys:
- By default they are `volume_mute`, `volume_up` and `volume_down`.
- When holding <kbd>Shift</kbd>, they are `microphone_mute`, `brightness_up` and `brightness_down`.

**🔣 Function layer**

The <kbd>FN</kbd> key behave following these rules:
- If the user hold down it, they can access the function layer and combine it with any Mod keys they want.
- If the user tap it, it will send a <kbd>GUI</kbd> tap for WM usage.

> *If you just using some normal desktop environment, alternatively you can set it so user can tap to enable <kbd>GUI</kbd> for one keypress (combinable with other Mod keys).*

The function layer design are extremely simple and easy to remember:
- <kbd>F1</kbd> - <kbd>F12</kbd> all lined up on the bottom row.
- All number keys are on the left hand spread in two row instead of the 3 row numpad design so the fingers don't have to often reach to the bottom row unnaturally.
- Arrow keys are inverted T shape + <kbd>PGUP</kbd>, <kbd>PGDN</kbd> on the right hand similar to [Thinkpad's Arrow and <kbd>PGUP</kbd>, <kbd>PGDN</kbd> keys](https://github.com/NNBnh/bkey-old/blob/master/image/movements/thinkpad.png?raw=true).

<br>
</details>
</blockquote>

I like to have a tiny/<40% keyboard because I prefer my finger to stay comfy on the home row without stretching out too much. Of course this mean that some keys need to be on the new layer, but many people, even me in the past, designed the system keybind with 3 to 4 layers which make the keymap unnecessarily complicated. Therefore I will only make 2.5 layers on this design:
- The default layer.
- One simple function layer.
- And a vertical combos _"layer"_.

I also like to have my keyboard split with thumb cluster for maximal ergonomics, therefor any split 3x5+3 is good enough. After years of keyboard layout brainstorming, this is what I come up with, I call it **Dead Sim layout** because this layout is dead simple:

<p align="center"><img src="https://user-images.githubusercontent.com/43980777/154833505-be1617c0-6700-46df-b17d-06f274d077c1.png"></p>
<p align="center"><a href="http://www.keyboard-layout-editor.com/#/gists/924bfb0600c3ea71dea6ba55828f9889">Keyboard layout editor file</a>

On each keycap:
- The label on top represent the keybind on the default layer.
- The small label in the middle represent the keybind on the function layer.
- The underlined label in the bottom represent the modifier/layer that will be activate only when the user hold that keydown, tap it will simply sent that current layer key's keybind ([mod-tap](https://docs.qmk.fm/#/mod_tap)).

The grey joint between two keys represent the keybind when pressing those two keys at the same time ([combos](http://combos.gboards.ca/docs/combos)).

> _If the user hold down the key with underlined label for 2 second with out pressing other key in that period, it will instead hold down that current layer key's keybind (this also work if you holding down other keys before hold down the key with underlined label)._

### 🔡 Default layer

All Mods key are now on the thumb cluster to avoid [RSI pinky problem](https://en.wikipedia.org/wiki/Repetitive_strain_injury "Repetitive Strain Injury"). But I also add <kbd>CTRL</kbd> mod-tap to <kbd>ENTER</kbd> so user can perform <kbd>CTRL</kbd>+<kbd>ALT</kbd>+... shotcut without leaving the home position.

> #### 🚫 Why I don't use home row mods
>
> _Although [Home row mods](https://precondition.github.io/home-row-mods) is pretty convenient improvement over tradition mod key positions, I bring a lot of complexity to the user experience and even the layout it self <sup>(e.g<a href="https://precondition.github.io/home-row-mods#disabling-home-row-mods-when-gaming">1</a>, <a href="https://precondition.github.io/home-row-mods#putting-home-row-mods-on-almost-all-layers">2</a>, <a href="https://precondition.github.io/home-row-mods#use-caps-lock">3</a>)</sup>. And if you are a fast typer, you could accidentally invocation of key shortcuts._

All character, number, symbol and important function keys (<kbd>SPACE</kbd>, <kbd>ENTER</kbd>, <kbd>TAB</kbd>, <kbd>ESC</kbd>, <kbd>BS</kbd>) are all available on the default layer, all require only one keypress, this is important for programer who use those key frequently. But this layout only have 36 keys, how can we cramp all those keybind without adding some extra layer? That is when we use vertical combos:

### 🚦 Vertical combos

Vertical combos is [combos](http://combos.gboards.ca/docs/combos) bind to two adjacent keys on the same column, user trigger vertical combos by pressing those two keys at the same time in between those key with one finger.

#### 📔 Story

When I used to think the [4x6 Dactyl-ManuForm keyboard](https://config.qmk.fm/#/handwired/dactyl_manuform/4x6/LAYOUT) is the smallest keyboard that I can use without making the layout nonsensically complex. I browsing through the [Absolem Club's Discord](https://zealot.hu/absolem/#club) and stumbled upon this comment [this comment](https://discord.com/channels/714176584269168732/846328975570763806/849943329953284096). At the first glance I thought this is just an average complicate layout, because I used to think: "those small keyboard only usable with complex layout". Then I saw the combos section, let's it sink in for a few second, I realize how brilliant it is.

#### ❓ Reason

Add vertical combos doesn't come with any drawback surprisingly, think about it:
- Because on the keyboard especially ortholinear one, it's designed so each column only got assigned to one finger, even two columns got assigned to the index fingers. So user will hardly ever accidentally trigger those combos with two finger when they just want to use non combos keybind.
- What applications/games required user to press a combos of two keys **on the same column** to perform an action? Non, or at least it's extremely rare! Therefore it's doesn't affect the user experience with non combos keybind on applications/games.

Compared to binding key to a separate layer which require 2-3 keypress to trigger a keybind, vertical combos only require 1 keypress. Of course vertical combos is a bit more difficult than pressing a regular key but it's still faster/easier than pressing key on other layer. And pressing vertical combos is not even that clumsy, [stenography](http://www.openstenoproject.org) user have use this daily for decade comfortable.

Using vertical combos is like having 2 more rows on your keyboard that you can easily reach without stretching much. It's also nearly double the keybinds count.

#### 🛠️ Execution

> _Inspire from the stenography, keycaps should have vertical gap between two keys as short as possible._

Because the top vertical combos row is easier to reach than the bottom vertical combos row:
- The numbers row will be on the bottom because according to [this chart](http://xahlee.info/comp/computer_language_char_distribution.html) numbers is less frequently use that symbols.
- Symbols and a few function keys will be place on the top row, those keys will be place roughly to the [same chart](http://xahlee.info/comp/computer_language_char_distribution.html).

#### 🚥 Horizontal combos?

Why not using horizontal combos? because user can accidentally trigger the combos pretty easy, examples:
- A combo between <kbd>W</kbd> and <kbd>E</kbd> could be accidentally trigger when type the word "we" too fast.
- A combo between <kbd>E</kbd> and <kbd>R</kbd> could be accidentally trigger in a FPS game when player try to reload with <kbd>R</kbd> while move forward with <kbd>E</kbd> (using [ESDF](http://use-esdf.org)).

But as I previously stated:

> Because on the keyboard especially ortholinear one, it's designed so each column only got assigned to one finger, even **<u>two columns got assigned to the index fingers</u>**...

So we could adding combos to the keyboard like [this](http://www.keyboard-layout-editor.com/#/gists/6b1392de7a56df88aecf96eb511fcc23) without accidentally trigger the combos. Though I don't do this because my current layout already have enough keys, this just add more complexity. Plus it's will be a bit more difficult to press on keyboard with column offset.

### 🔣 Function layer

The <kbd>SYS=</kbd>, <kbd>SYS-</kbd> and <kbd>SYS+</kbd> keys:
- By default they are `volume_mute`, `volume_up` and `volume_down`.
- When holding <kbd>Shift</kbd>, they are `microphone_mute`, `brightness_up` and `brightness_down`.

On the right pad, arrow keys are inverted T shape + <kbd>PGUP</kbd>, <kbd>PGDN</kbd> on the right hand similar to [Thinkpad's Arrow and <kbd>PGUP</kbd>, <kbd>PGDN</kbd> keys](https://github.com/NNBnh/bkey-old/blob/master/image/movements/thinkpad.png?raw=true). <kbd>INS</kbd> and <kbd>BREAK</kbd> are include for sysadmin operation. <kbd>NEXT</kbd>, <kbd>PREV</kbd> and <kbd>PLAY</kbd> (play/pause) are include for basic media playback.

## 💻 Workflow

my workflow can be summed up like this:

- No tiling.
- No workspace.
- Maximize da [UX](https://en.wikipedia.org/wiki/User_experience).

<sup>Basically "Less is more".<sup>

I have explain why I prefer floating WM over tiling WM on [WHICH](https://github.com/NNBnh/dots/wiki/which#-windows-manager) so go check it out then come back. After reading that you must have notice that I alway full screen every apps, so how do I manipulate windows and navigate between them? The answer: I use `menu4all` ([preview](https://github.com/NNBnh/dotfiles/releases/tag/v3.3.0)), a menu that:
- Display time and battery percent.
- List all windows and WM actions with a prefix characters.
- Similar to [link hints](https://lydell.github.io/LinkHints), if user type out that 1-2 prefix characters it will switch to that window or perform that action.

> _I bind to the <kbd>GUI</kbd> key tap, user can still hold down that key to perform other shotcut._
>
> _If user press <kbd>GUI</kbd> when inside the menu, it will switch to the previous focused window, this make switching back and forth between 2 windows very fast and convenient._

With this I can navigate through windows blazing fast, with just 2-3 keypress to jump to the exact window that I want. Way faster that the tradition tiling WM where you have to switch to the correct workspace, spam <kbd>ALT</kbd>+<kbd>TAB</kbd> or <kbd>GUI</kbd> + [Arrow keys] to the exact window that I want which requires from 2 sometime up to 7 keypress.

Because of this method plus I already full screen most of my windows, I don't find workspace ([virtual desktop](https://en.wikipedia.org/wiki/Virtual_desktop)) to be useful to my workflow anymore, therefore I ditch it.

### 🖱️ Pointer device

Although I use a keyboard focus workflow, I'm not obsessed with doing everything with a keyboard. Some task like move/resize window, web browsing, graphic design... is better suited for pointer device.

I have switch from using mouse to tablet and now I'm mainly using touchpad because it's very ergonomic. Having a touchpad right under my keyboard is super convenient. No need for [link hints](https://lydell.github.io/LinkHints), I can move my two thumbs on the touchpad to quickly navigate while still maintain my hands on the typing position. And it's not slow at all, I can easily navigate the web at 9/10 the speed of using mouse without moving my hand far to the right.

Current use cases:
- Touchpad for regular uses.
- Tablet for drawing or when in heavy uses.
- Mouse only plugged in for gaming.

## 💌 Credits

Special thanks to:
- [**Keyboard guide**](http://xahlee.info/kbd/keyboarding.html) by [Xah Lee](http://xahlee.info/index.html)
- [**Vertical combos idea**](https://discord.com/channels/714176584269168732/846328975570763806/849747903497109524) by [Okke Formsma](https://github.com/okke-formsma)