Install necessary packages:

    sudo apt-get update
    sudo apt-get install imagemagick libmagickcore-dev libmagickwand-dev

Install the gem:

    gem install rmagick

***

## Ubuntu 15.10 note

Note that if you try to install this gem in ubuntu **15.10**, then error can happened:

`Can't install RMagick 2.13.1. Can't find Magick-config in ...`

All you need is preload PATH variable with additional path to ImageMagick lib.

`PATH="/usr/lib/x86_64-linux-gnu/ImageMagick-6.8.9/bin-Q16:$PATH"`

then run `gem install rmagick`

[source of solution](https://github.com/rmagick-temp/rmagick/issues/133#issuecomment-102964435)