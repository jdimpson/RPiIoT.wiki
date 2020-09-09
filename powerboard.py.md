Code: https://github.com/jdimpson/RPiIoT/powerboard.py

Given a hardware baseline as defined in the  [PowerBoard](http://github.com/jdimpson/PowerBoard) and [PowerHolder](http://github.com/jdimpson/PowerHolder) PCB projects, I wrote the first version of code that became powerboard.py, that roughly implemented the following functionality:
> When running from boot, pulse until wifi gets link  
>                      then off after wifi gets link  
> When button is short pressed, toggle solid LED on/off  
> When button is long pressed (>=5 sec), flash until by poweroff  
> When low battery is asserted, flash for 60 secs, continue flash until poweroff  
> Poweroff overrules low battery overrules short button overrules wifi state  

THe WiFi flash functionality is currently commented out because it annoyed me, and added a grace period which will stop the shutdown countdown if external power is acquired.

Commandline Usage:

Default with no command line args will implement the algorithm above, assuming the pins for LED, Button, and LBO signal are as used by the PowerBoard and PowerHolder PCBs.   
> pi@raspberrypi:~ $ powerboard.py  
> led=27 but=17 lbo=26  
> None  
> lbo: checking for low battery output signal from pin 26, 2020-09-08 20:55:45.400830  
> lbo: current LBO reading: 0  
> lbo: no battery reading, assuming on wall power. no low battery monitoring will occur. lbo exiting.  
> no battery reading, assuming on wall power. no low battery monitoring will occur. lbo exiting.  

> pi@raspberrypi:~ $ powerboard.py but=17 
> led=None but=17 lbo=None  
