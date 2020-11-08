**1. &#x1F535; CLIENT [Game Server Login](https://docs.polserver.com/packets/index.php?Packet=0x91)**

<pre>00000000   91 D7 B6 D7 48 61 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ····Ha··························
00000020   00 00 00 61 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ···a····························
00000040   00                                                                                                   ·                               
</pre>

**2. &#x1F534; SERVER [Enable locked client features](https://docs.polserver.com/packets/index.php?Packet=0xB9)**

<pre>00000000   B9 92 DB                                                                                             ···                             
</pre>

**3. &#x1F534; SERVER [Characters / Starting Locations](https://docs.polserver.com/packets/index.php?Packet=0xA9)**

<pre>00000000   A9 03 E4 07 47 65 6E 65  72 69 63 20 50 6C 61 79  65 72 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ····Generic Player··············
00000020   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000040   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000060   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000080   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
000000A0   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
000000C0   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
000000E0   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000100   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000120   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000140   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000160   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000180   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
000001A0   00 00 00 00 00 00 00 00  09 00 4E 65 77 20 48 61  76 65 6E 00 00 00 00 00  00 00 00 00 00 00 00 00   ··········New Haven·············
000001C0   00 00 00 00 00 00 00 00  00 4E 65 77 20 48 61 76  65 6E 20 42 61 6E 6B 00  00 00 00 00 00 00 00 00   ·········New Haven Bank·········
000001E0   00 00 00 00 00 00 00 00  01 59 65 77 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ·········Yew····················
00000200   00 00 00 00 00 00 00 00  54 68 65 20 45 6D 70 61  74 68 20 41 62 62 65 79  00 00 00 00 00 00 00 00   ········The Empath Abbey········
00000220   00 00 00 00 00 00 00 02  4D 69 6E 6F 63 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ········Minoc···················
00000240   00 00 00 00 00 00 00 54  68 65 20 42 61 72 6E 61  63 6C 65 00 00 00 00 00  00 00 00 00 00 00 00 00   ·······The Barnacle·············
00000260   00 00 00 00 00 00 03 42  72 69 74 61 69 6E 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ·······Britain··················
00000280   00 00 00 00 00 00 54 68  65 20 57 61 79 66 61 72  65 72 27 73 20 49 6E 6E  00 00 00 00 00 00 00 00   ······The Wayfarer's Inn········
000002A0   00 00 00 00 00 04 4D 6F  6F 6E 67 6C 6F 77 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ······Moonglow··················
000002C0   00 00 00 00 00 54 68 65  20 53 63 68 6F 6C 61 72  73 20 49 6E 6E 00 00 00  00 00 00 00 00 00 00 00   ·····The Scholars Inn···········
000002E0   00 00 00 00 05 54 72 69  6E 73 69 63 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ·····Trinsic····················
00000300   00 00 00 00 54 68 65 20  54 72 61 76 65 6C 65 72  27 73 20 49 6E 6E 00 00  00 00 00 00 00 00 00 00   ····The Traveler's Inn··········
00000320   00 00 00 06 4A 68 65 6C  6F 6D 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ····Jhelom······················
00000340   00 00 00 54 68 65 20 4D  65 72 63 65 6E 61 72 79  20 49 6E 6E 00 00 00 00  00 00 00 00 00 00 00 00   ···The Mercenary Inn············
00000360   00 00 07 53 6B 61 72 61  20 42 72 61 65 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ···Skara Brae···················
00000380   00 00 54 68 65 20 46 61  6C 63 6F 6E 65 72 27 73  20 49 6E 6E 00 00 00 00  00 00 00 00 00 00 00 00   ··The Falconer's Inn············
000003A0   00 08 56 65 73 70 65 72  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ··Vesper························
000003C0   00 54 68 65 20 49 72 6F  6E 77 6F 6F 64 20 49 6E  6E 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ·The Ironwood Inn···············
000003E0   00 00 11 E8                                                                                          ····                            
</pre>

**4. &#x1F535; CLIENT [Character Creation ( KR + SA 3D clients only )](https://docs.polserver.com/packets/index.php?Packet=0x8D)**

<pre>00000000   8D 00 92 ED ED ED ED 00  00 00 01 47 65 6E 65 72  69 63 20 50 6C 61 79 65  72 00 00 00 00 00 00 00   ···········Generic Player·······
00000020   00 00 00 00 00 00 00 00  00 55 6E 6B 6E 6F 77 6E  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ·········Unknown················
00000040   00 00 00 00 00 00 00 01  41 00 00 23 23 0A 03 FF  00 00 00 00 00 00 00 00  01 00 02 00 04 00 03 00   ········A··##···················
00000060   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 0B 04 6A 00 00 0C 00   ···························j····
00000080   00 00 00 0D 00 00 13 DB  0F 03 FF 3B 44 10 04 4E  00 00                                              ···········;D··N··              
</pre>

**5. &#x1F534; SERVER [Client Version](https://docs.polserver.com/packets/index.php?Packet=0xBD)**

<pre>00000000   BD 00 03                                                                                             ···                             
</pre>

**6. &#x1F534; SERVER [Char Locale and Body](https://docs.polserver.com/packets/index.php?Packet=0x1B)**

<pre>00000000   1B 00 00 00 02 00 00 00  00 01 90 0D AF 0A 0E 00  0E 00 00 FF FF FF FF 00  00 00 00 1C 00 10 00 00   ································
00000020   00 00 00 00 00                                                                                       ·····                           
</pre>

**7. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 06 00 08 01                                                                                    ······                          
</pre>

**8. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 29 00 18 00 00 00  04 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ··)·····························
00000020   00 00 00 00 00 00 00 00  00                                                                          ·········                       
</pre>

**9. &#x1F534; SERVER [Seasonal Information](https://docs.polserver.com/packets/index.php?Packet=0xBC)**

<pre>00000000   BC 00 01                                                                                             ···                             
</pre>

**10. &#x1F534; SERVER [Enable locked client features](https://docs.polserver.com/packets/index.php?Packet=0xB9)**

<pre>00000000   B9 92 DB                                                                                             ···                             
</pre>

**11. &#x1F534; SERVER [Draw Game Player](https://docs.polserver.com/packets/index.php?Packet=0x20)**

<pre>00000000   20 00 00 00 02 01 90 00  83 FF 10 0D AF 0A 0E 00  00 00 0E                                            ··················             
</pre>

**12. &#x1F534; SERVER [Draw Game Player](https://docs.polserver.com/packets/index.php?Packet=0x20)**

<pre>00000000   20 00 00 00 02 01 90 00  83 FF 10 0D AF 0A 0E 00  00 00 0E                                            ··················             
</pre>

**13. &#x1F534; SERVER [Overall Light Level](https://docs.polserver.com/packets/index.php?Packet=0x4F)**

<pre>00000000   4F 00                                                                                                O·                              
</pre>

**14. &#x1F534; SERVER [Personal Light Level](https://docs.polserver.com/packets/index.php?Packet=0x4E)**

<pre>00000000   4E 00 00 00 02 00                                                                                    N·····                          
</pre>

**15. &#x1F534; SERVER [Draw Game Player](https://docs.polserver.com/packets/index.php?Packet=0x20)**

<pre>00000000   20 00 00 00 02 01 90 00  83 FF 10 0D AF 0A 0E 00  00 00 0E                                            ··················             
</pre>

**16. &#x1F534; SERVER [Draw Object](https://docs.polserver.com/packets/index.php?Packet=0x78)**

<pre>00000000   78 00 59 00 00 00 02 01  90 0D AF 0A 0E 0E 00 83  FF 10 03 40 00 00 32 0E  75 15 40 00 00 37 13 CC   x·Y················@··2·u·@··7··
00000020   0D 40 00 00 39 9F 03 16  06 DA 40 00 00 3C 13 FF  01 40 00 00 3E 9F 7B 11  00 02 40 00 00 3F 95 39   ·@··9·····@······@····{···@··?·9
00000040   04 00 02 40 00 00 40 97  0F 03 06 BF 7F FF FB F5  BB 44 0F 03 FF 00 00 00  00                        ···@··@··········D·······       
</pre>

**17. &#x1F534; SERVER [Status Bar Info](https://docs.polserver.com/packets/index.php?Packet=0x11)**

<pre>00000000   11 00 A7 00 00 00 02 47  65 6E 65 72 69 63 20 50  6C 61 79 65 72 00 00 00  00 00 00 00 00 00 00 00   ·······Generic Player···········
00000020   00 00 00 00 00 00 43 00  43 00 06 00 00 23 00 23  00 0A 00 23 00 23 00 0A  00 0A 00 00 03 E8 00 02   ······C·C····#·#···#·#··········
00000040   00 3E 00 DE 01 00 E1 00  05 00 04 00 03 00 03 00  03 00 00 00 0F 00 15 00  00 00 00 FF FF FF FF FF   ································
00000060   FF FF FF FF FF 00 00 00  2D 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ········-·······················
00000080   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
000000A0   00 00 43 00 23 00 0A                                                                                 ··C·#··                         
</pre>

**18. &#x1F534; SERVER [Request War Mode](https://docs.polserver.com/packets/index.php?Packet=0x72)**

<pre>00000000   72 00 00 32 00                                                                                       r··2·                           
</pre>

**19. &#x1F534; SERVER [Draw Object](https://docs.polserver.com/packets/index.php?Packet=0x78)**

<pre>00000000   78 00 59 00 00 00 02 01  90 0D AF 0A 0E 0E 00 83  FF 10 03 40 00 00 32 0E  75 15 40 00 00 37 13 CC   x·Y················@··2·u·@··7··
00000020   0D 40 00 00 39 9F 03 16  06 DA 40 00 00 3C 13 FF  01 40 00 00 3E 9F 7B 11  00 02 40 00 00 3F 95 39   ·@··9·····@······@····{···@··?·9
00000040   04 00 02 40 00 00 40 97  0F 03 06 BF 7F FF FB F5  BB 44 0F 03 FF 00 00 00  00                        ···@··@··········D·······       
</pre>

**20. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 00 00 00 02 40 AB FD  35                                                                          ·····@··5                       
</pre>

**21. &#x1F534; SERVER [Enable locked client features](https://docs.polserver.com/packets/index.php?Packet=0xB9)**

<pre>00000000   B9 92 DB                                                                                             ···                             
</pre>

**22. &#x1F534; SERVER [Draw Game Player](https://docs.polserver.com/packets/index.php?Packet=0x20)**

<pre>00000000   20 00 00 00 02 01 90 00  83 FF 10 0D AF 0A 0E 00  00 00 0E                                            ··················             
</pre>

**23. &#x1F534; SERVER [Status Bar Info](https://docs.polserver.com/packets/index.php?Packet=0x11)**

<pre>00000000   11 00 A7 00 00 00 02 47  65 6E 65 72 69 63 20 50  6C 61 79 65 72 00 00 00  00 00 00 00 00 00 00 00   ·······Generic Player···········
00000020   00 00 00 00 00 00 43 00  43 00 06 00 00 23 00 23  00 0A 00 23 00 23 00 0A  00 0A 00 00 03 E8 00 02   ······C·C····#·#···#·#··········
00000040   00 3E 00 DE 01 00 E1 00  05 00 04 00 03 00 03 00  03 00 00 00 0F 00 15 00  00 00 00 FF FF FF FF FF   ································
00000060   FF FF FF FF FF 00 00 00  2D 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ········-·······················
00000080   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
000000A0   00 00 43 00 23 00 0A                                                                                 ··C·#··                         
</pre>

**24. &#x1F534; SERVER [Request War Mode](https://docs.polserver.com/packets/index.php?Packet=0x72)**

<pre>00000000   72 00 00 32 00                                                                                       r··2·                           
</pre>

**25. &#x1F534; SERVER [Draw Object](https://docs.polserver.com/packets/index.php?Packet=0x78)**

<pre>00000000   78 00 59 00 00 00 02 01  90 0D AF 0A 0E 0E 00 83  FF 10 03 40 00 00 32 0E  75 15 40 00 00 37 13 CC   x·Y················@··2·u·@··7··
00000020   0D 40 00 00 39 9F 03 16  06 DA 40 00 00 3C 13 FF  01 40 00 00 3E 9F 7B 11  00 02 40 00 00 3F 95 39   ·@··9·····@······@····{···@··?·9
00000040   04 00 02 40 00 00 40 97  0F 03 06 BF 7F FF FB F5  BB 44 0F 03 FF 00 00 00  00                        ···@··@··········D·······       
</pre>

**26. &#x1F534; SERVER [Login Complete](https://docs.polserver.com/packets/index.php?Packet=0x55)**

<pre>00000000   55                                                                                                   U                               
</pre>

**27. &#x1F534; SERVER [Time](https://docs.polserver.com/packets/index.php?Packet=0x5B)**

<pre>00000000   5B 07 36 21                                                                                          [·6!                            
</pre>

**28. &#x1F534; SERVER [Seasonal Information](https://docs.polserver.com/packets/index.php?Packet=0xBC)**

<pre>00000000   BC 00 01                                                                                             ···                             
</pre>

**29. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 06 00 08 01                                                                                    ······                          
</pre>

**30. &#x1F534; SERVER [Compressed Gump](https://docs.polserver.com/packets/index.php?Packet=0xDD)**

<pre>00000000   DD 03 44 00 00 00 01 0A  EE 12 4B 00 00 00 00 00  00 00 1C 00 00 01 AB 00  00 08 86 78 9C 8D D5 6D   ··D·······K················x···m
00000020   6E 83 30 0C 06 E0 1D 25  47 88 9D 38 C0 71 BA 16  B5 68 FD 40 85 FD 59 B5  BB CF 81 AE 24 4E 34 4F   n·0····%G··8·q···h·@··Y·····$N4O
00000040   48 88 D6 6F C2 53 55 AF  F2 30 D7 DB FE 7C 9B 7A  F3 FD E0 C7 C3 30 8D CF  0F E3 EE D8 1B FB 7A 82   H··o·SU··0···|·z·····0········z·
00000060   F8 74 EF A7 E1 AB 1F 87  3D 0F A8 35 1D 5A 6B BA  C6 60 88 C3 F7 CF 79 BE  5D 0D 99 E0 0C 05 BB DC   ·t······=··5·Zk··`····y·]·······
00000080   1A 0E E2 BA CB 73 CC 59  9E 23 02 AD 77 E2 9D 6D  B9 BB 5D 37 0F CD F2 A2  6D 79 E0 FD D1 BB E5 16   ·····s·Y·#··w··m··]7····my······
000000A0   D6 A5 36 5F 4B 7C 2D 6B  81 27 E8 E3 F0 F8 79 19  79 34 0F E7 FE 60 1A BE  C0 06 83 3C 0D EB 7C 7F   ··6_K|-k·'····y·y4···`········|·
000000C0   EA F7 1F FD 7D BE EF AE  53 3A E7 D1 69 BE 9C E3  72 C3 AF 6C F9 7B 1B BF  5F AF 0D 05 50 61 89 9F   ····}···S:··i···r··l·{··_···Pa··
000000E0   04 A0 C1 00 34 5A 96 48  71 E0 13 1D 08 1D 62 45  87 B9 0E 51 D3 21 6A BA  2C 91 EA 90 12 1D 0A 9D   ····4Z·Hq·····bE···Q·!j·,·······
00000100   73 15 9D CB 75 CE 69 3A  E7 34 5D 96 C8 FE D8 90  E8 9C D0 79 5F D1 F9 5C  E7 BD A6 F3 5E D3 65 89   s···u·i:·4]········y_··\····^·e·
00000120   54 E7 9B 44 E7 85 8E A8  A2 23 51 07 D2 74 44 9A  2E 4B A4 3A 6A 13 1D 09  1D A7 3B 89 EB 64 57 39   T··D·····#Q··tD·.K·:j·····;··dW9
00000140   F2 77 59 1D 28 6D DD 02  A2 AE 0E 7F 65 A1 D2 D7  C2 86 B6 2C AC A2 8B 7D  54 7C 79 44 76 76 23 36   ·wY·(m······e······,···}T|yDvv#6
00000160   95 D2 96 44 28 5B AB 10  63 29 15 62 1E 91 C5 DD  88 6D A5 B9 25 11 CB EA  2A C4 D8 4C 85 98 47 64   ···D([··c)·b·····m··%···*··L··Gd
00000180   7B 37 62 57 A9 6F 49 74  65 7F 15 62 AC A7 42 CC  23 B2 C2 1B 11 E4 E1 11  4B 5C 1A 7D D9 62 C5 18   {7bW·oIte··b··B·#·······K\·}·b··
000001A0   4B AA 18 F3 88 2C 72 62  7C 1D 21 CB D1 2F FE 52  FD E8 87 78 23 B3 1E 45  FF 38 FA DF 7E 00 FA 62   K····,rb|·!··/·R···x#··E·8··~··b
000001C0   44 05 00 00 00 0C 00 00  00 B9 00 00 03 C2 78 9C  AD 93 5B 0A C2 30 10 45  CF 52 04 5F A0 E0 0A B4   D·············x···[··0·E·R·_····
000001E0   60 45 7F 7C D2 16 FD F0  4B 6D C4 62 6B D4 FA D8  BE D7 22 B8 81 61 98 90  84 B9 87 C9 4D 42 8B 3E   `E·|····Km·bk·····"··a······MB··
00000200   07 1C 17 1E 1A EF 04 5A  87 0C 89 19 33 61 C9 82  84 1A 23 CD 66 CA 88 01  75 ED FF 23 60 AB EA 94   ·······Z····3a····#·f···u··#`···
00000220   82 4C 8C 9E 01 2D 96 76  C7 51 11 F1 14 C9 B1 C7  2B CE 74 4D E8 57 69 9D  3A 0E 2B 6A 29 56 DB 80   ·L···-·v·Q······+·tM·Wi·:·+j)V··
00000240   3B 57 45 22 75 AE B4 F0  74 C3 A9 D2 3A 1A 46 34  6F D2 D7 4A 3A 2F 0F 4B  9A 26 AE 79 5E 46 67 FC   ;WE"u···t···:·F4o··J:/·K·&·y^Fg·
00000260   BE C2 D4 E4 2E 23 29 8B  5F 67 1D 03 DE 5A 7F C3  F1 96 E2 A6 17 9D C9 3D  0B EF A6 22 E5 E4 1F 1C   ····.#)·_g···Z·········=···"····
00000280   F4 93 99 00 00 00 0C 00  00 00 B9 00 00 03 C2 78  9C AD 93 5B 0A C2 30 10  45 CF 52 04 5F A0 E0 0A   ···············x···[··0·E·R·_···
000002A0   B4 60 45 7F 7C D2 16 FD  F0 4B 6D C4 62 6B D4 FA  D8 BE D7 22 B8 81 61 98  90 84 B9 87 C9 4D 42 8B   ·`E·|····Km·bk·····"··a······MB·
000002C0   3E 07 1C 17 1E 1A EF 04  5A 87 0C 89 19 33 61 C9  82 84 1A 23 CD 66 CA 88  01 75 ED FF 23 60 AB EA   ········Z····3a····#·f···u··#`··
000002E0   94 82 4C 8C 9E 01 2D 96  76 C7 51 11 F1 14 C9 B1  C7 2B CE 74 4D E8 57 69  9D 3A 0E 2B 6A 29 56 DB   ··L···-·v·Q······+·tM·Wi·:·+j)V·
00000300   80 3B 57 45 22 75 AE B4  F0 74 C3 A9 D2 3A 1A 46  34 6F D2 D7 4A 3A 2F 0F  4B 9A 26 AE 79 5E 46 67   ·;WE"u···t···:·F4o··J:/·K·&·y^Fg
00000320   FC BE C2 D4 E4 2E 23 29  8B 5F 67 1D 03 DE 5A 7F  C3 F1 96 E2 A6 17 9D C9  3D 0B EF A6 22 E5 E4 1F   ·····.#)·_g···Z·········=···"···
00000340   1C F4 93 99                                                                                          ····                            
</pre>

**31. &#x1F534; SERVER [Unicode Speech message](https://docs.polserver.com/packets/index.php?Packet=0xAE)**

<pre>00000000   AE 00 FA FF FF FF FF FF  FF 00 03 B2 00 03 45 4E  55 00 53 79 73 74 65 6D  00 00 00 00 00 00 00 00   ··············ENU·System········
00000020   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 57 00 65 00 6C 00 63  00 6F 00 6D 00 65 00 2C   ·················W·e·l·c·o·m·e·,
00000040   00 20 00 47 00 65 00 6E  00 65 00 72 00 69 00 63  00 20 00 50 00 6C 00 61  00 79 00 65 00 72 00 21   · ·G·e·n·e·r·i·c· ·P·l·a·y·e·r·!
00000060   00 20 00 54 00 68 00 65  00 72 00 65 00 20 00 69  00 73 00 20 00 63 00 75  00 72 00 72 00 65 00 6E   · ·T·h·e·r·e· ·i·s· ·c·u·r·r·e·n
00000080   00 74 00 6C 00 79 00 20  00 31 00 20 00 75 00 73  00 65 00 72 00 20 00 6F  00 6E 00 6C 00 69 00 6E   ·t·l·y· ·1· ·u·s·e·r· ·o·n·l·i·n
000000A0   00 65 00 2C 00 20 00 77  00 69 00 74 00 68 00 20  00 34 00 34 00 20 00 69  00 74 00 65 00 6D 00 73   ·e·,· ·w·i·t·h· ·4·4· ·i·t·e·m·s
000000C0   00 20 00 61 00 6E 00 64  00 20 00 32 00 20 00 6D  00 6F 00 62 00 69 00 6C  00 65 00 73 00 20 00 69   · ·a·n·d· ·2· ·m·o·b·i·l·e·s· ·i
000000E0   00 6E 00 20 00 74 00 68  00 65 00 20 00 77 00 6F  00 72 00 6C 00 64 00 2E  00 00                     ·n· ·t·h·e· ·w·o·r·l·d·.··      
</pre>

**32. &#x1F534; SERVER [Unicode Speech message](https://docs.polserver.com/packets/index.php?Packet=0xAE)**

<pre>00000000   AE 00 62 FF FF FF FF FF  FF 00 03 B2 00 03 45 4E  55 00 53 79 73 74 65 6D  00 00 00 00 00 00 00 00   ··b···········ENU·System········
00000020   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 54 00 68 00 65 00 20  00 70 00 61 00 67 00 65   ·················T·h·e· ·p·a·g·e
00000040   00 20 00 71 00 75 00 65  00 75 00 65 00 20 00 69  00 73 00 20 00 65 00 6D  00 70 00 74 00 79 00 2E   · ·q·u·e·u·e· ·i·s· ·e·m·p·t·y·.
00000060   00 00                                                                                                ··                              
</pre>

**33. &#x1F534; SERVER [Overall Light Level](https://docs.polserver.com/packets/index.php?Packet=0x4F)**

<pre>00000000   4F 00                                                                                                O·                              
</pre>

**34. &#x1F534; SERVER [Personal Light Level](https://docs.polserver.com/packets/index.php?Packet=0x4E)**

<pre>00000000   4E 00 00 00 02 00                                                                                    N·····                          
</pre>

**35. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 33 0F F1 00  00 01 00 37 00 78 00 40  00 00 32 00 00                                     %@··3······7·x·@··2··           
</pre>

**36. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 33 43 FC 42  7C                                                                          ·@··3C·B|                       
</pre>

**37. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 34 0E ED 00  03 E8 00 37 00 53 01 40  00 00 32 00 00                                     %@··4······7·S·@··2··           
</pre>

**38. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 34 42 DB 6E  58                                                                          ·@··4B·nX                       
</pre>

**39. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 35 0A 28 00  00 01 00 9F 00 54 02 40  00 00 32 00 00                                     %@··5·(······T·@··2··           
</pre>

**40. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 35 42 33 73  94                                                                          ·@··5B3s·                       
</pre>

**41. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 36 0F 52 00  00 01 00 4C 00 5A 03 40  00 00 32 00 00                                     %@··6·R····L·Z·@··2··           
</pre>

**42. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 36 43 25 50  1A                                                                          ·@··6C%P·                       
</pre>

**43. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 38 0E 21 00  00 03 00 69 00 47 04 40  00 00 32 00 00                                     %@··8·!····i·G·@··2··           
</pre>

**44. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 38 40 F7 26  DD                                                                          ·@··8@·&·                       
</pre>

**45. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 3A 0E 21 00  00 32 00 3C 00 62 05 40  00 00 32 00 00                                     %@··:·!··2···b·@··2··           
</pre>

**46. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 3A 42 BD E0  A4                                                                          ·@··:B···                       
</pre>

**47. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 3B 0F 9F 00  00 01 00 24 00 48 06 40  00 00 32 00 00                                     %@··;······$·H·@··2··           
</pre>

**48. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 3B 42 33 76  E3                                                                          ·@··;B3v·                       
</pre>

**49. &#x1F534; SERVER [Add Item To Container](https://docs.polserver.com/packets/index.php?Packet=0x25)**

<pre>00000000   25 40 00 00 3D 13 FF 00  00 01 00 7E 00 64 07 40  00 00 32 00 00                                     %@··=······~·d·@··2··           
</pre>

**50. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 3D 41 30 49  00                                                                          ·@··=A0I·                       
</pre>

**51. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 32 0E 75 00  15 00 00 00 02 00 00                                                        .@··2·u········                 
</pre>

**52. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 32 40 AE 4D  07                                                                          ·@··2@·M·                       
</pre>

**53. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 37 13 CC 00  0D 00 00 00 02 00 00                                                        .@··7··········                 
</pre>

**54. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 37 43 07 EF  7B                                                                          ·@··7C··{                       
</pre>

**55. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 39 1F 03 00  16 00 00 00 02 06 DA                                                        .@··9··········                 
</pre>

**56. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 39 43 C7 37  12                                                                          ·@··9C·7·                       
</pre>

**57. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 3C 13 FF 00  01 00 00 00 02 00 00                                                        .@·············                 
</pre>

**58. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 3C 41 C2 8B  AB                                                                          ·@···A···                       
</pre>

**59. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 3E 1F 7B 00  11 00 00 00 02 00 02                                                        .@····{········                 
</pre>

**60. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 3E 43 C7 37  B5                                                                          ·@···C·7·                       
</pre>

**61. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 3F 15 39 00  04 00 00 00 02 00 02                                                        .@··?·9········                 
</pre>

**62. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 3F 43 C7 3D  F7                                                                          ·@··?C·=·                       
</pre>

**63. &#x1F534; SERVER [Worn Item](https://docs.polserver.com/packets/index.php?Packet=0x2E)**

<pre>00000000   2E 40 00 00 40 17 0F 00  03 00 00 00 02 06 BF                                                        .@··@··········                 
</pre>

**64. &#x1F534; SERVER [SE Introduced Revision](https://docs.polserver.com/packets/index.php?Packet=0xDC)**

<pre>00000000   DC 40 00 00 40 43 C7 3F  01                                                                          ·@··@C·?·                       
</pre>

**65. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 91 00                                                                              ····%···                        
</pre>

**66. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 95 00                                                                              ····%···                        
</pre>

**67. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 96 00                                                                              ····%···                        
</pre>

**68. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 F5 00                                                                              ····%···                        
</pre>

**69. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 F6 00                                                                              ····%···                        
</pre>

**70. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 F8 00                                                                              ····%···                        
</pre>

**71. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 F9 00                                                                              ····%···                        
</pre>

**72. &#x1F534; SERVER [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 08 00 25 01 FA 00                                                                              ····%···                        
</pre>

**73. &#x1F535; CLIENT [Get Player Status](https://docs.polserver.com/packets/index.php?Packet=0x34)**

<pre>00000000   34 ED ED ED ED 05 00 00  00 02                                                                       4·········                      
</pre>

**74. &#x1F535; CLIENT [General Information Packet](https://docs.polserver.com/packets/index.php?Packet=0xBF)**

<pre>00000000   BF 00 09 00 0B 45 4E 55  00                                                                          ·····ENU·                       
</pre>

**75. &#x1F535; CLIENT [Open Chat Window](https://docs.polserver.com/packets/index.php?Packet=0xB5)**

<pre>00000000   B5 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
00000020   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ································
</pre>

**76. &#x1F534; SERVER [Send Skills](https://docs.polserver.com/packets/index.php?Packet=0x3A)**

<pre>00000000   3A 02 10 02 00 01 00 00  00 00 00 03 E8 00 02 01  2C 01 2C 00 03 E8 00 03  00 00 00 00 00 03 E8 00   :···············,·,·············
00000020   04 00 00 00 00 00 03 E8  00 05 00 00 00 00 00 03  E8 00 06 00 00 00 00 00  03 E8 00 07 00 00 00 00   ································
00000040   00 03 E8 00 08 00 00 00  00 00 03 E8 00 09 00 00  00 00 00 03 E8 00 0A 00  00 00 00 00 03 E8 00 0B   ································
00000060   00 00 00 00 00 03 E8 00  0C 00 00 00 00 00 03 E8  00 0D 00 00 00 00 00 03  E8 00 0E 00 00 00 00 00   ································
00000080   03 E8 00 0F 00 00 00 00  00 03 E8 00 10 00 00 00  00 00 03 E8 00 11 00 00  00 00 00 03 E8 00 12 01   ································
000000A0   C2 01 C2 00 03 E8 00 13  00 00 00 00 00 03 E8 00  14 00 00 00 00 00 03 E8  00 15 00 00 00 00 00 03   ································
000000C0   E8 00 16 00 00 00 00 00  03 E8 00 17 00 00 00 00  00 03 E8 00 18 00 00 00  00 00 03 E8 00 19 00 00   ································
000000E0   00 00 00 03 E8 00 1A 00  00 00 00 00 03 E8 00 1B  00 00 00 00 00 03 E8 00  1C 01 F4 01 F4 00 03 E8   ································
00000100   00 1D 00 00 00 00 00 03  E8 00 1E 00 00 00 00 00  03 E8 00 1F 00 00 00 00  00 03 E8 00 20 00 00 00   ···························· ···
00000120   00 00 03 E8 00 21 00 00  00 00 00 03 E8 00 22 00  00 00 00 00 03 E8 00 23  00 00 00 00 00 03 E8 00   ·····!········"········#········
00000140   24 00 00 00 00 00 03 E8  00 25 00 00 00 00 00 03  E8 00 26 00 00 00 00 00  03 E8 00 27 00 00 00 00   $········%········&········'····
00000160   00 03 E8 00 28 00 00 00  00 00 03 E8 00 29 01 5E  01 5E 00 03 E8 00 2A 00  00 00 00 00 03 E8 00 2B   ····(········)·^·^····*········+
00000180   00 00 00 00 00 03 E8 00  2C 00 00 00 00 00 03 E8  00 2D 00 00 00 00 00 03  E8 00 2E 00 00 00 00 00   ········,········-········.·····
000001A0   03 E8 00 2F 00 07 00 07  00 03 E8 00 30 00 00 00  00 00 03 E8 00 31 00 00  00 00 00 03 E8 00 32 00   ···/········0········1········2·
000001C0   00 00 00 00 03 E8 00 33  00 0D 00 0D 00 03 E8 00  34 00 00 00 00 00 03 E8  00 35 00 00 00 00 00 03   ·······3········4········5······
000001E0   E8 00 36 00 00 00 00 00  03 E8 00 37 00 00 00 00  00 03 E8 00 38 00 00 00  00 00 03 E8 00 39 00 00   ··6········7········8········9··
00000200   00 00 00 03 E8 00 3A 00  00 00 00 00 03 E8 00 00                                                     ······:·········                
</pre>

**77. &#x1F535; CLIENT [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 07 00 00 00 02                                                                                 ·······                         
</pre>

**78. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 89 00 01 00 00 00  02 00 00 00 AB FD 35 00  10 05 BD 00 24 20 00 09  00 47 00 65 00 6E 00 65   ··············5·····$ ···G·e·n·e
00000020   00 72 00 69 00 63 00 20  00 50 00 6C 00 61 00 79  00 65 00 72 00 09 00 20  00 00 10 2F 32 00 46 53   ·r·i·c· ·P·l·a·y·e·r··· ···/2·FS
00000040   00 74 00 61 00 66 00 66  00 09 00 3C 00 42 00 41  00 53 00 45 00 46 00 4F  00 4E 00 54 00 20 00 43   ·t·a·f·f·····B·A·S·E·F·O·N·T· ·C
00000060   00 4F 00 4C 00 4F 00 52  00 3D 00 23 00 46 00 46  00 44 00 37 00 30 00 30  00 3E 00 4F 00 77 00 6E   ·O·L·O·R·=·#·F·F·D·7·0·0···O·w·n
00000080   00 65 00 72 00 00 00 00  00                                                                          ·e·r·····                       
</pre>

**79. &#x1F535; CLIENT [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 3F 40 00 00 32 40  00 00 33 40 00 00 34 40  00 00 35 40 00 00 36 40  00 00 37 40 00 00 38 40   ··?@··2@··3@··4@··5@··6@··7@··8@
00000020   00 00 39 40 00 00 3A 40  00 00 3B 40 00 00 3C 40  00 00 3D 40 00 00 3E 40  00 00 3F 40 00 00 40      ··9@··:@··;@···@··=@···@··?@··@ 
</pre>

**80. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 41 00 01 40 00 00  32 00 00 00 AE 4D 07 00  0F 9E D5 00 00 00 10 5E  95 00 04 32 00 37 00 00   ··A··@··2····M·········^···2·7··
00000020   10 5C 71 00 18 38 00 09  00 31 00 32 00 35 00 09  00 32 00 34 00 09 00 35  00 35 00 30 00 00 00 00   ·\q··8···1·2·5···2·4···5·5·0····
00000040   00                                                                                                   ·                               
</pre>

**81. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 2D 00 01 40 00 00  33 00 00 03 FC 42 7C 00  0F EA 1B 00 0C 61 00 20  00 62 00 6F 00 6F 00 6B   ··-··@··3····B|······a· ·b·o·o·k
00000020   00 00 10 5E 95 00 02 32  00 00 00 00 00                                                              ···^···2·····                   
</pre>

**82. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 3B 00 01 40 00 00  34 00 00 02 DB 6E 58 00  10 05 B7 00 1A 31 00 30  00 30 00 30 00 09 00 23   ··;··@··4····nX······1·0·0·0···#
00000020   00 31 00 30 00 32 00 33  00 38 00 32 00 31 00 00  10 5E 95 00 02 37 00 00  00 00 00                  ·1·0·2·3·8·2·1···^···7·····     
</pre>

**83. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 21 00 01 40 00 00  35 00 00 02 33 73 94 00  0F 9A 88 00 00 00 10 5E  94 00 02 31 00 00 00 00   ··!··@··5···3s·········^···1····
00000020   00                                                                                                   ·                               
</pre>

**84. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 6D 00 01 40 00 00  36 00 00 03 25 50 1A 00  0F 9F B2 00 00 00 10 5E  94 00 02 31 00 00 10 2E   ··m··@··6···%P·········^···1···.
00000020   33 00 06 31 00 30 00 30  00 00 10 31 30 00 0A 31  00 30 00 09 00 31 00 32  00 00 10 31 2F 00 04 32   3··1·0·0···10··1·0···1·2···1/··2
00000040   00 73 00 00 10 31 32 00  04 31 00 30 00 00 10 33  C0 00 00 00 10 31 36 00  00 00 10 2F 1F 00 0A 33   ·s···12··1·0···3·····16····/···3
00000060   00 36 00 09 00 33 00 36  00 00 00 00 00                                                              ·6···3·6·····                   
</pre>

**85. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 63 00 01 40 00 00  37 00 00 03 07 EF 7B 00  0F A4 2C 00 00 00 10 5E  95 00 02 36 00 00 10 2E   ··c··@··7·····{···,····^···6···.
00000020   60 00 02 32 00 00 10 2E  5F 00 02 34 00 00 10 2E  5D 00 02 33 00 00 10 2E  61 00 02 33 00 00 10 2E   `··2···._··4···.]··3···.a··3···.
00000040   5E 00 02 33 00 00 10 31  32 00 04 32 00 35 00 00  10 2F 1F 00 0A 33 00 36  00 09 00 33 00 36 00 00   ^··3···12··2·5···/···3·6···3·6··
00000060   00 00 00                                                                                             ···                             
</pre>

**86. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 35 00 01 40 00 00  38 00 00 00 F7 26 DD 00  10 05 B7 00 14 33 00 09  00 23 00 31 00 30 00 32   ··5··@··8····&·······3···#·1·0·2
00000020   00 33 00 36 00 31 00 37  00 00 10 5E 94 00 02 31  00 00 00 00 00                                     ·3·6·1·7···^···1·····           
</pre>

**87. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 2B 00 01 40 00 00  39 00 00 03 C7 37 12 00  0F AF 63 00 00 00 10 5E  95 00 02 33 00 00 10 31   ··+··@··9····7····c····^···3···1
00000020   32 00 04 31 00 30 00 00  00 00 00                                                                    2··1·0·····                     
</pre>

**88. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 37 00 01 40 00 00  3A 00 00 02 BD E0 A4 00  10 05 B7 00 16 35 00 30  00 09 00 23 00 31 00 30   ··7··@··:············5·0···#·1·0
00000020   00 32 00 33 00 36 00 31  00 37 00 00 10 5E 95 00  02 35 00 00 00 00 00                               ·2·3·6·1·7···^···5·····         
</pre>

**89. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 21 00 01 40 00 00  3B 00 00 02 33 76 E3 00  0F 9F FF 00 00 00 10 5E  94 00 02 31 00 00 00 00   ··!··@··;···3v·········^···1····
00000020   00                                                                                                   ·                               
</pre>

**90. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 71 00 01 40 00 00  3C 00 00 01 C2 8B AB 00  0F A4 5F 00 00 00 10 5E  95 00 02 36 00 00 10 2E   ··q··@············_····^···6···.
00000020   33 00 06 31 00 30 00 30  00 00 10 31 30 00 0A 31  00 30 00 09 00 31 00 34  00 00 10 31 2F 00 08 32   3··1·0·0···10··1·0···1·4···1/··2
00000040   00 2C 00 35 00 73 00 00  10 31 32 00 04 32 00 35  00 00 10 33 C0 00 00 00  10 31 34 00 00 00 10 2F   ·,·5·s···12··2·5···3·····14····/
00000060   1F 00 0A 33 00 33 00 09  00 33 00 33 00 00 00 00  00                                                 ···3·3···3·3·····               
</pre>

**91. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 71 00 01 40 00 00  3D 00 00 01 30 49 00 00  0F A4 5F 00 00 00 10 5E  95 00 02 36 00 00 10 2E   ··q··@··=···0I····_····^···6···.
00000020   33 00 06 31 00 30 00 30  00 00 10 31 30 00 0A 31  00 30 00 09 00 31 00 34  00 00 10 31 2F 00 08 32   3··1·0·0···10··1·0···1·4···1/··2
00000040   00 2C 00 35 00 73 00 00  10 31 32 00 04 32 00 35  00 00 10 33 C0 00 00 00  10 31 34 00 00 00 10 2F   ·,·5·s···12··2·5···3·····14····/
00000060   1F 00 0A 33 00 31 00 09  00 33 00 31 00 00 00 00  00                                                 ···3·1···3·1·····               
</pre>

**92. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 2B 00 01 40 00 00  3E 00 00 03 C7 37 B5 00  0F AF DB 00 00 00 10 5E  95 00 02 32 00 00 10 31   ··+··@·······7·········^···2···1
00000020   32 00 04 31 00 30 00 00  00 00 00                                                                    2··1·0·····                     
</pre>

**93. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 2B 00 01 40 00 00  3F 00 00 03 C7 3D F7 00  0F A5 99 00 00 00 10 5E  95 00 02 32 00 00 10 31   ··+··@··?····=·········^···2···1
00000020   32 00 04 31 00 30 00 00  00 00 00                                                                    2··1·0·····                     
</pre>

**94. &#x1F534; SERVER [Mega Cliloc](https://docs.polserver.com/packets/index.php?Packet=0xD6)**

<pre>00000000   D6 00 2B 00 01 40 00 00  40 00 00 03 C7 3F 01 00  0F A7 6F 00 00 00 10 5E  95 00 02 32 00 00 10 31   ··+··@··@····?····o····^···2···1
00000020   32 00 04 31 00 30 00 00  00 00 00                                                                    2··1·0·····                     
</pre>

