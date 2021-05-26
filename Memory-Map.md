This is the memory map for an A2000 and also with any updates we are going to do.

| Address Range        | Size| Normal Usage    | Updated Usage   |
|----------------------|-----|-----------------|-----------------|
| 0x000000-0FFFFF      | 1MB | 1MByte Chip Ram | 1MByte Chip Ram |
| 0x100000-1FFFFF      | 1MB | Reserved        | 1MByte Chip Ram With 2MB Agnus|
| 0x200000-9FFFFF      | 8MB | Fast/Auto Conf  | 8Mbyte Fast Ram |
| 0xA00000-A7FFFF      | 512kB| Reserved        | Reserved        |
| 0xA80000-BEFFFF      | 1472kB| Reserved       | Reserved        |
| 0xBF0000-BFFFFF      | 64kB  |	CIAs 8520 CIAs and timers | CIAs 8520 CIAs and timers|
| 0xC00000-C7FFFF        | 512kB | Slow Fast Ram/Reserved|Slow Fast Ram/Reserved|
| 0xC80000-CFFFFF        | 512kB | Slow Fast Ram/Reserved|Slow Fast Ram/Reserved|
| 0xD00000-D7FFFF        | 512kB | Slow Fast Ram/Reserved|Slow Fast Ram/Reserved|
| 0xD80000-D8FFFF        | 64kB  | Reserved | Reserved |
| 0xD90000-D9FFFF        | 64kB  | Reserved | Reserved |
| 0xDA0000-DBFFFF        | 128kB | Reserved | Reserved |
| 0xDC0000-DCFFFF        | 64kB  | RTC | RTC |
| 0xDD0000-DD0FFF        | 4kB   | Reserved | Reserved |
| 0xDD1000-DD3FFF        | 12kB  | Reserved | Reserved |
| 0xDD4000-DDFFFF        | 48kB  | Reserved | Reserved |
| 0xDE0000-DEFFFF        | 64kB  | Reserved | Reserved | 
| 0xDF0000-DFFFFF        | 64kB  | Custom Chips | Custom Chips|
| 0xE00000-E7FFFF        | 512kB | Reserved | Reserved |
| 0xE80000-E8FFFF        | 64kB  | AutoConf Initial | AutoConf Initial|
| 0xE90000-EFFFFF        | 448kB | Secondary AutoConf | Seconday AutoConf |
| 0xF00000-F70000        | 512kB | Reserved (Extended Rom) | Reserved (Extended Rom)|
| 0xF80000-FFFFFF        | 512kB | Kickstart (256k version starts at 0xFC0000) | Kickstart (256k version starts at 0xFC0000)|
