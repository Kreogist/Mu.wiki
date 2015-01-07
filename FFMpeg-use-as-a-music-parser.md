The introduction of FFMpeg is here present in [Wikipedia](http://en.wikipedia.org/wiki/FFmpeg).

This documentation is going to show you how to use FFMpeg to get the property information about a music.

## Add FFMpeg to your project.
First, add FFMpeg libraries to your projects:

    LIBS += -lavformat -lavcodec -lavutil

Include FFMpeg's headers, here we used extern to add FFMpeg header files:

    extern "C"
    {
    #include <libavcodec/avcodec.h>
    #include <libavutil/avutil.h>
    #include <libavformat/avformat.h>
    }

Before you used FFMpeg, you should initialize all the muxers, demuxers and protocols of FFMpeg by using `av_register_all()`.