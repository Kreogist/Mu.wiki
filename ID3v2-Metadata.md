The introduction of ID3v2 is here present on [id3.org](http://id3.org/ID3v2Easy).

## Structure

ID3v2 has three major version: ID3v2.2 or lower, ID3v2.3 and ID3v2.4. The latest version of ID3v2 is ID3v2.4. But most of the code we can find is ID3v2.3, and it's useless.

### ID3v2.2(ID3v2.00)

This is the very beginning version of ID3v2. You can find the official document [here](http://id3.org/id3v2-00) for id3.org. The tag is placed at the head of the file. It starts with a 10-byte header. Follows several frames.

* Header

The header starts with a 3-byte identifier, follows 2-byte version, 2-byte flags and 4-byte tag content size.

     ID3/file identifier      "ID3"
     ID3 version              $02 00
     ID3 flags                %xx000000
     ID3 size             4 * %0xxxxxxx

* ID3v2.00 style frame

The frame of ID3v2.00 starts with 3-byte information identifier, like "TT2" for title, "TRK" for track number, follows 3-byte frame content size.

     Frame identifier        "TT2"
     Frame size              $xx xx xx
     Data                    $xx xx xx ...

For text frame, it always starts with one byte text encoding identifier. 

     Frame identifier        "TT2"
     Frame size              $xx xx xx
     Text encoding           $xx
     Information             <textstring>

Here are these encoding bytes meaning (From ID3v2.4 but it is ID3v2.00 and ID3v2.3 compatible, ID3v2.3 and lower don't have definition for UTF-8):

     0 = ISO 8859-1
     1 = UTF-16 BE/LE
     2 = UTF-16
     3 = UTF-8