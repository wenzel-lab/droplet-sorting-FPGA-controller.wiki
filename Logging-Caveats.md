The logging functionality is currently implemented without a buffer.
There were some unsuccessful attempts at implementing a ring buffer where
the necessary pointers worked but the data was not written correctly.
The furthest commit for the buffer was [d5967d](https://github.com/npeschke/pyrpl/tree/d5967d6ebb513f1dbcb3a5387bba7e1028696d07)

Currently, the logger uses three memory addresses that are continually
read by a c application running on the ARM processor on the RedPitaya.
Thus, the application is vulnerable to scheduling delays of the OS and
is also potentially not able to keep up fully with the FPGA. Still,
positive droplets should be logged without problems because they take
long enough for the c application to keep up.

This is not ideal and should be kept in mind until a better 
implementation is available.