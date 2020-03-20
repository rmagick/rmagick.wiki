## Prerequisite
- the [DevKit](http://rubyinstaller.org/add-ons/devkit)

## Install ImageMagick
### Download ImageMagick binary
from http://www.imagemagick.org/script/download.php#windows
(legacy binaries: https://www.imagemagick.org/download/binaries/)

for Ruby x64:
- ImageMagick-\*-Q\*-x64-dll.exe (e.g. ImageMagick-6.9.1-3-Q16-x64-dll.exe)

for Ruby x86(32-bit):
- ImageMagick-\*-Q\*-x86-dll.exe (e.g. ImageMagick-6.9.1-3-Q16-x86-dll.exe)

### Install ImageMagick
ImageMagick must be installed with the development headers option and the system path option.

Both options are checked:
- Add application directory to your system path
- Install development headers and libraries for C and C++

<img src="https://user-images.githubusercontent.com/199156/77183472-b72cbd00-6b11-11ea-8b9a-247bc1f9d8b1.png" width="50%">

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