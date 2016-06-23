## Prerequisite
- the [DevKit](http://rubyinstaller.org/add-ons/devkit)

## Install ImageMagick
### Download ImageMagick binary
from http://www.imagemagick.org/script/binary-releases.php#windows  
(legacy binaries: http://ftp.sunet.se/pub/multimedia/graphics/ImageMagick/binaries/)

for Ruby x64:
- ImageMagick-\*-Q\*-x64-dll.exe (e.g. ImageMagick-6.9.1-3-Q16-x64-dll.exe)

for Ruby x86(32-bit):
- ImageMagick-\*-Q\*-x86-dll.exe (e.g. ImageMagick-6.9.1-3-Q16-x86-dll.exe)

### Install ImageMagick
ImageMagick must be installed with the development headers option and the system path option.

Both options are checked:
- Add application directory to your system path
- Install development headers and libraries for C and C++

![imagemagick_install](https://cloud.githubusercontent.com/assets/6265511/7891038/fcb8d008-0684-11e5-9393-179e287f33e5.png)

## Setting Path

```bat
set CPATH="[path to ImageMagick]\include"
set LIBRARY_PATH="[path to ImageMagick]\lib"
```

e.g.
```bat
set CPATH="C:\Program Files\ImageMagick-6.9.1-Q16\include"
set LIBRARY_PATH="C:\Program Files\ImageMagick-6.9.1-Q16\lib"
```

## Install RMagick
Install the RMagick gem. You can get RMagick to compile on Windows with the command:

```sh
gem install rmagick -- '--with-opt-dir="[path to ImageMagick]"'
```

e.g.
```sh
gem install rmagick -- '--with-opt-dir="C:\Program Files\ImageMagick-6.9.1-Q16"'
```