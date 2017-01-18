
## Overlay details
On all macintoshes before the SE, the status of the overlay bit in the VIA controls the memory map.
When the bit is set, the overlay map will be used. Otherwise, the normal map will be used.
When the VIA initializes, the overlay bit will be set. 

On the SE, the memory map will switch automatically upon the first access to the ROM region
at 0x40 0000 to 0x4F FFFF. With a standard ROM, this occurs almost immediately, since the start
vector that the 68000 loads from address 0x00 0004 to determine where to begin execution, points
to 0x40 002A. 

## Original Macintosh Overlay Memory Map
| Start     | End       |   Mapping   |
|:---------:|:---------:|:-----------:|
| 0xFF FFF0 | 0xFF FFFF |  Autovector |
| 0xFA 0000 | 0xFF FFEF |  No device  |
| 0xF8 0000 | 0xF9 FFFF |  Test prog  |
| 0xF0 0000 | 0xF7 FFFF |  Phase Read |
| 0xE8 0000 | 0xEF FFFF |     VIA     |
| 0xE0 0000 | 0xE7 FFFF |  Reserved   |
| 0xD0 0000 | 0xDF FFFF |     IWM     |
| 0xC0 0000 | 0xCF FFFF |  No device  |
| 0xB0 0000 | 0xBF FFFF |  Phase/SCC  |
| 0xA0 0000 | 0xAF FFFF |  Reserved   |
| 0x90 0000 | 0x9F FFFF |  Phase/SCC  |
| 0x80 0000 | 0x8F FFFF |  Reserved   |
| 0x60 0000 | 0x7F FFFF |  RAM images |
| 0x52 0000 | 0x5F FFFF |  No device  |
| 0x50 0000 | 0x51 FFFF |  Reserved   |
| 0x40 0000 | 0x4F FFFF |  ROM images |
| 0x30 0000 | 0x3F FFFF |  No device  |
| 0x20 0000 | 0x2F FFFF |  ROM images |
| 0x10 0000 | 0x1F FFFF |  No device  |
| 0x02 0000 | 0x0F FFFF |  ROM images |
| 0x00 0000 | 0x01 FFFF |  ROM image  |


## Original Macintosh Normal Memory Map

| Start     | End       |   Mapping   |
|:---------:|:---------:|:-----------:|
| 0xFF FFF0 | 0xFF FFFF |  Autovector |
| 0xFA 0000 | 0xFF FFEF |  No device  |
| 0xF8 0000 | 0xF9 FFFF |  Test prog  |
| 0xF0 0000 | 0xF7 FFFF |  Phase Read |
| 0xE8 0000 | 0xEF FFFF |     VIA     |
| 0xE0 0000 | 0xE7 FFFF |  Reserved   |
| 0xD0 0000 | 0xDF FFFF |     IWM     |
| 0xC0 0000 | 0xCF FFFF |  No device  |
| 0xB0 0000 | 0xBF FFFF |  Phase/SCC  |
| 0xA0 0000 | 0xAF FFFF |  Reserved   |
| 0x90 0000 | 0x9F FFFF |  Phase/SCC  |
| 0x80 0000 | 0x8F FFFF |  Reserved   |
| 0x52 0000 | 0x7F FFFF |  No device  |
| 0x50 0000 | 0x51 FFFF |  Reserved   |
| 0x40 0000 | 0x4F FFFF |  ROM images |
| 0x00 0000 | 0x3F FFFF |  ROM image  |