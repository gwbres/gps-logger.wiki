### PCB

gps-logger/PCB contains the board PCB built with *eagle*:

```bash
eagle gps-logger/PCB/PCB.sch &
```

Board to control the GPS module with
an MSP430 and two push buttons.

![](https://github.com/gwbres/gps-logger/blob/master/PCB/top-bottom.png)

***

**Power consumption:**

the GPS receivers draws about _20 mA_, and the MSP430 about _1 µA_ most of the time (LPM3 hibernation mode) so the estimated overall consumption is 20 mA. With generic 900 mAh batteries I can theoretically keep it running for 45 hours.

***
**Prototyping board**

![](https://github.com/gwbres/gps-logger/blob/master/tests/proto-board1.png)

I used this board to test the code & and the programming interface. It is possible to interface the module with an FTDI/USB breakout to control the module from a host computer. The LED is ON when the user just pressed a button and the module does not accept any new input (busy/debouncing). Embedded functionalities are:

+ Start logger
+ Stop logger
+ Erase internal flash