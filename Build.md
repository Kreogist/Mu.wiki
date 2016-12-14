This part records how to let µ launch after compiling.

# Windows
(Under Construction)

# Mac OS X
## Download Bass plugins
For the default settings of Bass on Mac OS X, it could only play ALAC, AAC, WAV and MP3 codecs. It needs plugins to supports some other loss and lossless codecs like FLAC and OGG.

The plugin of Bass is provided on [un4seen](http://www.un4seen.com/). Here, we will use its FLAC codec for example. Download the `BASSFLAC` for Mac OS X. The file name is `bassflac24-osx.zip`. Decompress the file, the `libbassflac.dylib` is the plugin.

## Install the Bass plugins
µ could automatically load the Bass plugin, so put all the plugin under the executable binary file is okay. The path is `Path_to_mu.app/mu.app/Contents/MacOS/`. Copy all the `dylib` plugin files here.

## Fonts
Some fonts are needed for UI, for example, the clock fonts for the time. µ could automatically load the fonts at `Path_to_mu.app/mu.app/Contents/Resources/Fonts/`. Copy all the font files here. You can download fonts from our official site (bottom of [Chinese](http://kreogist.github.io/Mu/cn/downloads.html) and [English](http://kreogist.github.io/Mu/en/downloads.html) download page).

The following three fonts are needed:

 * **WenQuanYi Micro Hei (4.4 MB)** for user interface and lyrics fonts.
 * **sao (15 KB)** for SAO style dialog title
 * **096MKSD (23 KB)** for the time display font.

# Linux
(Under Construction)