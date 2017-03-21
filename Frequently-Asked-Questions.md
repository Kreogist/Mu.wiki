This FAQ tries to answer specific questions concerning µ. 

# Build
## How to use multi-process compiling?
MSVC on Windows, Qt Creator will use `jom` to distributes compiliation process on multiple cores. To enable/disable this feature, click 'Tools' in Qt Creator, and then 'Options'. On the left panel, select 'Build & Run', click 'General' tab, and then check/uncheck box the 'Use jom instead of nmake' to enable/disable this feature.

For LLVM on Mac OS X or GCC on Windows and Linux, to enable multiple process compiling, click 'Project' on the left bar. Scroll down to 'Build Steps'. Click the 'details' of the 'Make' row. At the 'Make parameters' part, input `-jx`. 'x' should be the number of process you want. It should normally to be the cores of your processors. e.g. For dual core processors, it should be `-j2`. On the next time you compile the project, it should use multi-process compiling.

# HomeBrew
## How to fixed `curl: (60) SSL certificate: Invalid certificate chain` error when installing FFMpeg?
This error is caused by the SSL certification of `ffmpeg.org`. On Mac OS X, to make it trust the certification, you need to access it with Safari.

This is an answer copied from [StackOverflow](http://stackoverflow.com/questions/18964175/how-to-fix-curl-60-ssl-certificate-invalid-certificate-chain) by Lewis Buckley to solve to SSL certificate chain problem for another website below, what you need to do is to change the url `https://registry.npmjs.org` to `https://ffmpeg.org`:

Using the Safari browser (not Chrome, Firefox or Opera) on Mac OS X 10.9 (Mavericks) visit https://registry.npmjs.org

![](https://i.stack.imgur.com/cnJPv.png)

Click the Show certificate button and then check the checkbox labelled Always trust. Then click Continue and enter your password if required.

![](https://i.stack.imgur.com/KJP6d.png)

Curl should now work with that URL correctly.