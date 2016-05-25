	MTA2 Format
	
	Header
	0x0		4 bytes		Magic						"MTA2"
	0x4		int			Unchunked Size
	0x8		byte		unknown						0x1
	0x9		37 bytes	Padding						0x00
	
	HEAD Chunk
	0x40	4 bytes		Chunk id					"HEAD"
	0x44	int			Chunk size					0xb0
	0x48	4 bytes		Padding						0x00
	0x4c	int			unknown						0x10
	0x50	int			unknown						0x7f
	0x54	short		unknown						0x40
	0x56	short		Channels * Tracks
	0x58	int			Loop Frame Start
	0x5c	int			Loop Frame End
	0x60	int			unknown						0x10
	0x64	int			Loop Start Offset / 0x10	Unchunked offset
	0x68	int 		Loop End Offset	/ 0x10		Unchunked offset
	0x6c	4 bytes		Padding						0x00
	0x70	int			Looping enabled				0 = no, 1 = yes
	0x74	8 bytes		Padding						0x00
	0x7c	float		Sample Rate					Usually 48000, 0 = 48000
	0x80	120 bytes	Padding						0x00
	
	0x10 could refer to bits per sample, and/or some alignment
	
	12 TRKP Chunks (starting at 0xf8, size of 0x68 each)
	0xf8	4 bytes		Chunk id					"TRKP"
	0xfc	4 bytes		Chunk size					0x68
	0x100	int			unknown						0x20
	0x104	short		unknown						0x7f7f
	0x106	byte		unknown						0x40
	0x107	byte		Channel Mask				If 0x00, then not in use
	0x108	2 bytes		Padding						0x00
	0x10a	1 byte		In Use						0 = no, 1 = yes
	0x10b	28 bytes	Padding						0x00
	0x127	1 byte		Looping enabled				0 = no, 1 = yes
	0x128	48 bytes	unknown						Look below
	0x158	10 bytes	Padding						0xff
	
	DATA Chunk
	0x7f8	4 bytes		Chunk id					"DATA"
	0x7fc	int		Total size of unchunked samples
	... sample data ...
	... padding ... 
	00 00 00 f0 00 00 00 10 00 00 00 00 [loop start chunk offset / 0x800]
	00 00 00 f0 00 00 00 10 [unk 4 bytes] 00 00 00 00
	... padding ..

	Channel Mask
	#define SPEAKER_FRONT_LEFT             0x1
	#define SPEAKER_FRONT_RIGHT            0x2
	#define SPEAKER_FRONT_CENTER           0x4
	#define SPEAKER_LOW_FREQUENCY          0x8
	#define SPEAKER_BACK_LEFT              0x10
	#define SPEAKER_BACK_RIGHT             0x20
	
	Typical Used TRKPs
	
	BGM, 4-channel, loops (in pair)
	54 52 4B 50 00 00 00 68 00 00 00 20 7F 7F 40 33
	00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01
	69 00 69 00 69 00 69 00 69 00 69 00 69 00 69 00
	69 00 69 00 69 00 69 00 69 00 69 00 69 00 69 00
	69 00 69 00 69 00 69 00 69 00 69 00 69 00 69 00
	FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
	
	DLBM, 1-channel, no loop (in pair)
	54 52 4B 50 00 00 00 68 00 00 00 20 7F 7F 40 04
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	5A 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
	
	BGM, 4-channel, 3-track, loops
	54 52 4B 50 00 00 00 68 00 00 00 20 7F 7F 40 33
	00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01
	5C 05 00 19 00 23 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
	
	Bottom-half may vary by track...
	some sort of volume modifier, fade control?
	All 00's seems to be valid as well.
	
	Notes: Most unknowns are constant from what I've seen.
	Typically, BGMs loop, DBMs do not.