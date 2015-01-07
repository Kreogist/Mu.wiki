The introduction of FFMpeg is here present in [Wikipedia](http://en.wikipedia.org/wiki/FFmpeg).

This documentation is going to show you how to use FFMpeg to get the property information about a music.

## Add FFMpeg to your project.
Here we used extern to add FFMpeg headers:

    extern "C"
    {
    #include <libavcodec/avcodec.h>
    #include <libavutil/avutil.h>
    #include <libavformat/avformat.h>
    }