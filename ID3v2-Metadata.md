The introduction of ID3v2 is here present on [id3.org](http://id3.org/ID3v2Easy).

ID3v2 has three major version: ID3v2.2 or lower, ID3v2.3 and ID3v2.4. The latest version of ID3v2 is ID3v2.4. But most of the code we can find is ID3v2.3, and it's useless. So we write our own ID3v2 tag reader.

## Structure

### ID3v2.00

This is the very beginning version of ID3v2. You can find the official document [here](http://id3.org/id3v2-00) from id3.org. The tag is placed at the head of the file. It starts with a 10-byte header. Follows several id3v2.00 frames.

* Header

The header starts with a 3-byte identifier, follows 2-byte version, 2-byte flags and 4-byte tag content size.

     ID3/file identifier      "ID3"
     ID3 version              $02 00
     ID3 flags                %xx000000
     ID3 size             4 * %0xxxxxxx

To calculate header size, in Mu we use this:

    header.size=(((quint32)rawHeader[6]<<21)&0b00001111111000000000000000000000)+
                (((quint32)rawHeader[7]<<14)&0b00000000000111111100000000000000)+
                (((quint32)rawHeader[8]<<7) &0b00000000000000000011111110000000)+
                ( (quint32)rawHeader[9]     &0b00000000000000000000000001111111);

Probably we don't need to do '&' anymore, because it has changed to unsigned.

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

     $00   ISO-8859-1 [ISO-8859-1]. Terminated with $00.
     $01   UTF-16 [UTF-16] encoded Unicode [UNICODE] with BOM. All
           strings in the same frame SHALL have the same byteorder.
           Terminated with $00 00.
     $02   UTF-16BE [UTF-16] encoded Unicode [UNICODE] without BOM.
           Terminated with $00 00.
     $03   UTF-8 [UTF-8] encoded Unicode [UNICODE]. Terminated with $00.

It should be pointed out here that many player writes ID3v2's frame using $00 for text encoding bytes, but its REAL meaning is using the default codec on that operating system. On Simplified Chinese Windows it use GB-codec, on English Windows it may use ISO-8859-1, on Linux it may use UTF-8. So this is a huge problem.

### ID3v2.3

This is the version which you can be find almost everywhere on the Internet. You can find the official document [here](http://id3.org/id3v2.3.0) from id3.org. It starts with a standard ID3v2 header, follows serval ID3v2.3 style frames.

* ID3v2.3 style frame

The frame of ID3v2.3 starts with 4-byte information identifier, but you can still use ID3v2.00 style identifier and left the last one byte as 0x00. After the identifier follows 4-byte frame size, 2-byte flags and then the data.

     Frame identifier        $xx xx xx xx
     Frame size              $xx xx xx xx
     Flags                   $xx xx
     Data                    $xx xx xx ...

To calculate a ID3v2.3 style frame size, in Mu we used the following code:

    return (((quint32)rawTagData[0]<<24)&0b11111111000000000000000000000000)+
           (((quint32)rawTagData[1]<<16)&0b00000000111111110000000000000000)+
           (((quint32)rawTagData[2]<<8 )&0b00000000000000001111111100000000)+
           ( (quint32)rawTagData[3]     &0b00000000000000000000000011111111);

### ID3v2.4

This is the latest version you can find on the official site. You can find these official documents on id3.org: [id3v2.4.0-changes](http://id3.org/id3v2.4.0-changes), [id3v2.4.0-frames](http://id3.org/id3v2.4.0-frames) and [id3v2.4.0-structure](http://id3.org/id3v2.4.0-structure). It may contains a footer, but I don't know if it has any uses.

It starts with a standard ID3v2 header, follows serval ID3v2.4 style frames, and a probably exist footer.

* ID3v2.4 style frame

It has the same struct as ID3v2.3, but it has a different way to calculate the frame size. To calculate a ID3v2.4 frame's size, we use these codes in Mu:

    return (((quint32)rawTagData[0]<<21)&0b00001111111000000000000000000000)+
           (((quint32)rawTagData[1]<<14)&0b00000000000111111100000000000000)+
           (((quint32)rawTagData[2]<<7 )&0b00000000000000000011111110000000)+
           ( (quint32)rawTagData[3]     &0b00000000000000000000000001111111);

It's the same way as calculating the total size of the tag. I think this can avoid a frame's size is larger than the total tag.

## Picture

The images are stored in PIC or APIC frame.

* APIC frame.

In ID3v2.3 or later, it provides APIC frame. The structure of APIC's data is:

     Text encoding      $xx
     MIME type          <text string> $00
     Picture type       $xx
     Description        <text string according to encoding> $00 (00)
     Picture data       <binary data>

If you are confused with the (00) at the end of description, see the encoding part at ID3v2.00 in this page.

* PIC frame.

This is the original image frame provides from ID3v2.00. And the data's structure is much more simple:

     Text encoding      $xx
     Image format       $xx xx xx
     Picture type       $xx
     Description        <textstring> $00 (00)
     Picture data       <binary data>