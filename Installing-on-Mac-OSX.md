1. Install ImageMagick

  Example:
  ```
  brew install imagemagick
  ```

1. Install RMagick

  Example:
  ```
  gem install rmagick
  ```

  You may get so many "deprecated" warnings and "use of undeclared identifier 'MagickSupport'" errors.

  In that case, you need to set the environment variable ```ARCHFLAGS``` appropriately.

  Example:
  ```
  ARCHFLAGS="-arch x86_64" gem install rmagick
  ```

  It is caused when:
  * ImageMagick is not built as a universal binary.
  * Your system can't figure out which architectures it should include.

  What happen:

  1. ImageMagick is built for x86_64

  1. Try to build RMagick for x86_64 and i386 (i.e. Universal binary)

  1. When linking library, RMagick build fail because ImageMagick's i386 binary is not found.
