<h1 align="center">Build your own font</h1>
<p align="center">With Iosevka customized build</p>
<p align="center"><a href="https://github.com/be5invis/Iosevka"><img src="https://raw.githubusercontent.com/be5invis/Iosevka/master/images/matrix.png"></a></p>
<h6 align="center">Artwork by <a href="https://github.com/be5invis">Belleve</a></h6>

## About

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

Make sure docker daemon is running in the background:

```sh
sudo dockerd &
```

Launch the docker command from the directory where your `private-build-plans.toml` is placed:

```sh
sudo docker run -it -v path/to/font:/build avivace/iosevka-build
```

Your built font files will be available in the `dist/`, now update the owner of the directory:

```sh
sudo chown -R $USER path/to/font/dist
```

## Credits
Special thanks to:
- [**Iosevka**](https://github.com/be5invis/Iosevka) by [Belleve](https://github.com/be5invis)
- [**Iosevka docker**](https://github.com/avivace/iosevka-docker) by [Antonio Vivace](https://github.com/avivace)