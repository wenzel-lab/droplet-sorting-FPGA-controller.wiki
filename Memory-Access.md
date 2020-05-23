# Memory Access on the RedPitaya
## Memory Architecture
The RedPitaya uses shared memory for communication between the FPGA and the ARM
processor. The memory is aligned to 4 bytes and has a width of 32 bits. This
means that if you tell the processor to read address 0x40000000 it will read
four bytes starting with address 0x40000000. Hence, it will read the addresses
0x40000000, 0x40000001, 0x40000002 and 0x40000003. Direct access to the
unaligned addresses 0x4000000(1..3) is disallowed because no matter what address
is givento the processor, it will always read four addresses starting with the
one given. This would open up the possibility for a process to write and read
from memory that is owned by another process
