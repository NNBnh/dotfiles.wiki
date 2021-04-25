<h1 align="center">Build your own font</h1>
<p align="center">With Iosevka customized build</p>
<p align="center"><img src="https://user-images.githubusercontent.com/43980777/115988712-26ae8f00-a5e5-11eb-88ff-ee54fd76609a.png"></p>

## About
> Build a custom [Iosevka](https://github.com/be5invis/Iosevka) font is easier than i thought.

This tutorial shows you how to build a [custom Iosevka](https://github.com/be5invis/Iosevka#customized-build) font with three lines of command, this is also how i made [*Bmono*](https://github.com/NNBnh/bmono).

## Contents
- [About](#about)
- [Contents](#contents)
- [Dependencies](#dependencies)
- [Configuration](#configuration)
- [Build](#build)
- [Credits](#credits)

## Dependencies
- [`docker`](https://www.docker.com) to handling the build environment

## Configuration
You can use [the Customizer](https://be5invis.github.io/Iosevka/customizer) to create the build plan, and/or manulally edit them, following [this instructions](https://github.com/be5invis/Iosevka#configuring-custom-build).

Then write it into a file name `private-build-plans.toml`

## Build
1. Make sure docker daemon is running in the background:

```sh
sudo dockerd
```

> Wait until this messages show up:
>
> ```console
> API listen on /var/run/docker.sock
> ```
>
> Press <kbd>Ctrl + z</kbd> (this will send the `^z` input) then run `bg` command to run it in the background

2. Launch the docker command from the directory where your `private-build-plans.toml` is placed:

```sh
sudo docker run -it -v path/to/font:/build avivace/iosevka-build
```

> *Your built font files will be available in the `dist/`*

3. Finally update the owner of the directory:

```sh
sudo chown -R $USER path/to/font/dist
```

## Credits
Special thanks to:
- [**Iosevka**](https://github.com/be5invis/Iosevka) by [Belleve](https://github.com/be5invis)
- [**Iosevka docker**](https://github.com/avivace/iosevka-docker) by [Antonio Vivace](https://github.com/avivace)