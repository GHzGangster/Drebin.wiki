	Seems to be based on XA ADPCM.

	Typical MTA2 Block
	00 00 00 00 00 04 00 90 00 00 00 00 00 00 00 00
	00 00 00 E0 00 00 00 20 00 00 00 E0 00 00 00 E0
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 F0 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
	
	Header
	int			Frame number				Starts at 0
	short		Channel mask
	short		Length of all blocks		0x90 * channels
	8 bytes		Padding						0x00
	
	Block Header x4
	6 bits	Sample 2						Second raw sample, drops the last 2 bits
	6 bits	Sample 1						First raw sample, drops the last 2 bits
	3 bits	Mod
	5 bits	Shift
	
	Nibbles
	4 bits	Sample nibble					Goes through decoding process
	
	Decoding process goes down 1 column of 4 bytes at a time, e.g.
	11 11 11 11 22 22 22 22 33 33 33 33 44 44 44 44
	11 11 11 11 22 22 22 22 33 33 33 33 44 44 44 44
	11 11 11 11 22 22 22 22 33 33 33 33 44 44 44 44
	
	General Process
	output = (smp1 * c1[mod] + smp2 * c2[mod] + nibble * c3[sh] + 128) >> 8
	Clamped to short range
	
	Tables
	
	c1
	{
		0, 240, 460, 392, 488, 460, 460, 240
	}
	
	c2
	{
		0, 0, -208, -220, -240, -240, -220, -104
	}
	
	c3
	{
		256, 335, 438, 573, 749, 979, 1281, 1675, 2190, 2864, 3746,
		4898, 6406, 8377, 10955, 14327, 18736, 24503, 32043, 41905,
		54802, 71668, 93724, 122568, 160290, 209620, 274133, 358500,
		468831, 613119, 801811, 1048576
	}