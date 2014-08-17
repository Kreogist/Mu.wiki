Here is the structure of FLAC's metadata:

	Size	Name				Description
	32		File Header 		Four fixed bytes: 0x66 0x4C 0x61 0x43 (fLaC)
			Metadata Block
				Header
	1				Last flag	If this block is the last block, it's 1, else 0.
	7				Block type	0: STREAMINFO
								1: PADDING
								2: APPLICATION
								3: SEEKTABLE
								4: VORBIS_COMMENT
								5: CUESHEET
								6: PICTURE
								7-126 : Reserved
								127: Invalid
	24			Length			The length of metadata, exclude the header.
	??			Data			The data of metadata.