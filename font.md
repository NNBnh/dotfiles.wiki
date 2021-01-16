<h1 align="center">Build your own font</h1>
<p align="center">Iosevka customized build</p>
<p align="center"><a href="https://github.com/be5invis/Iosevka"><img src="https://raw.githubusercontent.com/be5invis/Iosevka/master/images/matrix.png"></a></p>
<h6 align="center">Artwork by <a href="https://github.com/be5invis">Belleve</a></h6>

## About

## Contents
- [About](#about)
- [Contents](#contents)
- [Dependencies](#dependencies)
- [Build](#build)
- [Credits](#credits)

## Dependencies
- [Docker](https://www.docker.com) to handling the build environment

## Build

```sh
sudo dockerd &
```

```sh
sudo docker run -it -v path/to/font:/build avivace/iosevka-build
```

```sh
sudo chown -R $USER path/to/font/dist
```

## Credit
Special thanks to:
- [**Iosevka**](https://github.com/be5invis/Iosevka) by [Belleve](https://github.com/be5invis)
- [**Iosevka docker**](https://github.com/avivace/iosevka-docker) by [Antonio Vivace](https://github.com/avivace)