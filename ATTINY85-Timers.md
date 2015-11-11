



# Clock 0

### Clock 0 Select Bits

|  CS02  |  CS01  |  CS00  | Description |
|---|---|---|---|
|  0     |  0     |  0     |  No clock source (Timer/Counter stopped) |
|  0     |  0     |  1     |  clk I/O /(No prescaling) |
|  0     |  1     |  0     |  clk I/O /8 (From prescaler) |
|  0     |  1     |  1     |  clk I/O /64 (From prescaler)  |
|  1     |  0     |  0     |  clk I/O /256 (From prescaler) |
|  1     |  0     |  1     |  clk I/O /1024 (From prescaler) |
|  1     |  1     |  0     |  External clock source on T0 pin. Clock on falling edge. |
|  1     |  1     |  1     |  External clock source on T0 pin. Clock on rising edge. |


# Clock 1

### Clock 1 select bits

| CS13  | CS12  | CS11  | CS10  | Asynchronous Clocking Mode  |  Synchronous Clocking Mode |
|---|---|---|---|---|---|
| 0  | 0  | 0  | 0  | T/C1 stopped  |   T/C1 stopped |
| 0  | 0  | 0  | 1  | PCK  | CK  |
| 0  | 0  | 1  | 0  | PCK/2  | CK/2  |
| 0  | 0  | 1  | 1  | PCK/4  | CK/4  |
| 0  | 1  | 0  | 0  | PCK/8  | CK/8  |
| 0  | 1  | 0  | 1  | PCK/16  | CK/16  |
| 0  | 1  | 1  | 0  | PCK/32  | CK/32  |
| 0  | 1  | 1  | 1  | PCK/64  | CK/64  |
| 1  | 0  | 0  | 0  | PCK/128  | CK/128  |
| 1  | 0  | 0  | 1  | PCK/256  | CK/256  |
| 1  | 0  | 1  | 0  | PCK/512  | CK/512  |
| 1  | 0  | 1  | 1  | PCK/1024  | CK/1024  |
| 1  | 1  | 0  | 0  | PCK/2048  | CK/2048  |
| 1  | 1  | 0  | 1  | PCK/4096  | CK/4096  |
| 1  | 1  | 1  | 0  | PCK/8192  | CK/8192  |
| 1  | 1  | 1  | 1  | PCK/16384  | CK/16384  |                           
 

        
     
0                       0                       1                      0                                      CK/2
0                       0                       1                      1             PCK/4                         CK/4
0                       1                       0                      0             PCK/8                         CK/8
0                       1                       0                      1             PCK/16                       CK/16
0                       1                       1                      0             PCK/32                       CK/32
