# Reverse engineering / transferring packet formats
# WORK IN PROGRESS!
This is a short guide that covers reverse engineering a DDON packet format (via transferring symbols from an old debug version of the game).

## Prerequisites
1. IDA Pro 7.5 (+HexRays decompiler for x86/x64)
2. [PS4 module loader IDA plugin](https://github.com/SocraticBliss/ps4_module_loader)
3. Dumped/unpacked version of the PC client (v03.04.007)
4. Debug PS4 client (v02020005) [2016-12-21]
5. A binary dump of the packet (via decrypted pcaps)

In addition, this document expects existing knowledge/experience with reverse engineer and IDA.
	
## Setup
### IDA analysis -- PS4 client
Special steps are needed to load the DWARF debug symbols for the PS4 version:
1. Ensure the IDA PS4 module loader plugin is installed.
2. Load the `DDBORBIS.elf` file and allow it to fully load and finish auto-analysis.
3. Go to `Edit->Plugins->Load DWARF file` and select the `DDORBIS.elf` file.
	* This will take a **long** time, even on high-end computers. Be patient.

### IDA analysis -- PC client
1. Open the unpacked PC client with IDA and let the auto-analysis completely finish.
2. Go to `View->Local Types`, right click on entry area and select `Insert`, then paste the following definition:
```cpp
struct CPacket {
	void *vft;
	unsigned __int8 *data_start;
	unsigned __int8 *data_end;
	unsigned __int8 *read_offset;
	unsigned __int8 *write_offset;
};
```

3. Go to the following addresses and rename the functions:
```
CPacket::ReadInt64 => 0x008BC660
CPacket::Read8byte => 0x008BC6A0
CPacket::Read4byte_ => 0x008BC480
CPacket::Read4byte => 0x008BC4D0
CPacket::ReadUint16 => 0x008BC440
CPacket::ReadByte => 0x008BC410
CPacket::ReadBool => 0x008BC6E0
CPacket::ReadLengthPrefixedMtString => 0x008BC5B0
CPacket::ReadBuffer => 0x008BC750
```
**NOTE:** These were what I named the functions in my IDB before the debug symbols were found.

Spend a moment to understand and take note of how these functions work, as you will need to RE many other type-specific reader functions. Using `CPacket::Read4byte ` as an example:
![image](https://user-images.githubusercontent.com/8594162/149642906-bd47826c-2397-48d5-a987-70fc47622516.png)
The first argument is the class instance `this` pointer, and should be typed to `CPacket*`. The second argument is the output pointer:
![image](https://user-images.githubusercontent.com/8594162/149642964-bc0c63ba-2b6a-4eb8-a75b-f45b33e87ac5.png)
The function gets the pointer to the current data index in the packet reader, swaps the endianness and stores it to the output points, then increments the reader and returns the number of bytes read.





## Reverse engineering a format

### Finding the packet parser on the PC client
First, take the packet name or ID and find it's handler or writer address on the following document:
https://github.com/Andoryuuta/DDON_RE/blob/master/packet_docs/GamePackets.md

In this example, we will use be reverse engineering `S2C_STAGE_GET_STAGE_LIST_RES`. The handler address is at `0x7fd9e0` in the PC client.
![image](https://user-images.githubusercontent.com/8594162/149643406-b7739196-1955-49b1-9a6a-1b3d7066361b.png)
As this is a game server packet (`S2C` not `L2C`), this handler is a member method of the `cSeedGameSvConnection`, so called `cSeedGameSvConnection::OnPacket_S2C_STAGE_GET_STAGE_LIST_RES`. The first function argument is the `this` pointer, second argument is the `CPacket* packetReader`. Like such:
![image](https://user-images.githubusercontent.com/8594162/149643560-c075132b-6bbd-40fc-921b-001061455fbf.png)

Find the first function call that uses the `packetReader` within the function. I've renamed it to `S2C_STAGE_GET_STAGE_LIST_RES::Read`:
![image](https://user-images.githubusercontent.com/8594162/149643767-ca16664c-6292-47c6-8318-24e507ee0c47.png)
After renaming and retyping the second argument to `CPacket* packetReader`, we are finally at the packet parser function.
![image](https://user-images.githubusercontent.com/8594162/149643822-13878243-fc0c-4bf2-af21-3df009e0d13e.png)

### Finding the packet parser on the PS4 client
The PS4 debug client is a much older version of the game, so the packet names have changed a bit. Search for different substrings of the PC packet name in the IDA functions window until you find the packet.

For example, the PC packet name `S2C_STAGE_GET_STAGE_LIST_RES` does **not** directly appear in the PS4 binary. However, searching for `GET_STAGE_LIST_RES` does yield results:
![image](https://user-images.githubusercontent.com/8594162/149643917-8f04e741-4f1c-426f-b804-c031518303da.png)










