This FAQ tries to answer specific questions concerning µ. 

# HomeBrew
## How to fixed `curl: (60) SSL certificate: Invalid certificate chain` error when installing FFMpeg?
This error is caused by the SSL certification of `ffmpeg.org`. On Mac OS X, to make it trust the certification, you need to access it with Safari.

This is an answer copied from [StackOverflow](http://stackoverflow.com/questions/18964175/how-to-fix-curl-60-ssl-certificate-invalid-certificate-chain) by Lewis Buckley to solve to SSL certificate chain problem for another website:

Using the Safari browser (not Chrome, Firefox or Opera) on Mac OS X 10.9 (Mavericks) visit https://registry.npmjs.org

![](https://i.stack.imgur.com/cnJPv.png)

Click the Show certificate button and then check the checkbox labelled Always trust. Then click Continue and enter your password if required.

![](https://i.stack.imgur.com/KJP6d.png)

Curl should now work with that URL correctly.