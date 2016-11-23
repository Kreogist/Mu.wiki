To compile `mu`, it is quite different under different operating system.

# Windows
## Install Qt 5
We suggest you to compile `mu` using the official MSVC version Qt 5 releases for 64-bit Windows, and MinGW version Qt 5 releases for 32-bit Windows. You can downloaded the latest open source Qt 5 versions from its ![official site](https://www.qt.io/download-open-source/).

## FFMpeg
With the default configuration, it needs FFMpeg library for media file analysis. To get FFMpeg source code (GPLv3 License version), you can get it from its ![homepage](http://ffmpeg.org). To get the binary compiled version of FFMpeg, you can get it from ![Zeranoe](https://ffmpeg.zeranoe.com/builds/).

In the official `mu` releases, we are using the binary compiled version from Zeranoe. You need the 'Shared' and 'Dev' version of FFMpeg for the correct version of your compiler. If you are using MinGW version Qt release, you need to choose 32-bit version. If you are using MSVC version Qt release, you will need the 64-bit version.

After download those files, you need to ensure that Qt could find those library. Extract the 'Dev' and 'Shared' zipped files to a single folder. At that folder, it should contains directories like 'bin' and 'include'. One way to ensure that Qt could find the files is to copy all these folders to the Qt's directory. Suppose you installed Qt 5.7 MinGW version at `D:\Qt\`, then copy all these directories ('bin', 'include', etc.) to `D:\Qt\5.7\MinGW\`. At that folder, you should see 'bin' and 'include' directories as well. After this operation, all the FFMpeg files should be found by Qt.

### Bass
(Under construction)

# Mac OS X

# Linux