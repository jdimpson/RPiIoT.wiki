**Code:** https://github.com/jdimpson/RPiIoT/powerboard.py

Given a hardware baseline as defined in the [PowerBoard](http://github.com/jdimpson/PowerBoard) and [PowerHolder](http://github.com/jdimpson/PowerHolder) PCB projects, I wrote the first version of code that became powerboard.py, that roughly implemented the following functionality:
> When running from boot, pulse until wifi gets link  
>                      then off after wifi gets link  
> When button is short pressed, toggle solid LED on/off  
> When button is long pressed (>=5 sec), flash until by poweroff  
> When low battery is asserted, flash for 60 secs, continue flash until poweroff  
> Poweroff overrules low battery overrules short button overrules wifi state  

The WiFi flash functionality is currently commented out because it annoyed me, and I added a grace period which will stop the shutdown countdown if external power is acquired.

**Commandline Usage:**

Invoking with no command line args will follow the algorithm above, assuming the pins for LED, Button, and LBO signal are as used by the PowerBoard and PowerHolder PCBs. In this example, there's no signal currently on the LBO pin.  
> pi@raspberrypi:~ $ powerboard.py  
> led=27 but=17 lbo=26  
> None  
> lbo: checking for low battery output signal from pin 26, 2020-09-08 20:55:45.400830  
> lbo: current LBO reading: 0  
> lbo: no battery reading, assuming on wall power. no low battery monitoring will occur. lbo exiting.  
> no battery reading, assuming on wall power. no low battery monitoring will occur. lbo exiting.  

Again invoked with no command line args, still using default values for pins, but there's actually a signal on the LBO pin.  

> pi@eyespy:~ $ powerboard.py  
> led=27 but=17 lbo=26  
> None  
> lbo: checking for low battery output signal from pin 26, 2020-09-08 21:57:56.362830  
> lbo: current LBO reading: 1  

After a single click on the tactile button, the LED will turn on, and the following will be printed to console:

> toggling led  
>  
> Broadcast message from pi@eyespy (pts/2) (Tue Sep  8 21:58:12 2020):  
>  
> toggling led  

Single click again causes LED to turn off.

> toggling led  
>  
> Broadcast message from pi@eyespy (pts/2) (Tue Sep  8 21:58:18 2020):  
>  
> toggling led  
>  

Double click causes wpa_supplicant to reassociate to it's access point, if possible.  

> Can't popup; not in windowing environment  
> Reassociating ssid of wlan0  
>  
> Broadcast message from pi@eyespy (pts/2) (Tue Sep  8 21:58:46 2020):  
>  
> Reassociating ssid of wlan0  
>  
> IPv4 address is 10.0.0.75  

You can control what GPIO pins have button, LED, or LBO signal attached to them. Note that if you define any of these pins, then any pins that are not defined won't be used. This is different than when you don't define any pins at all, which as shown in the previous example will default to the pins used in the PowerBoard and PowerHolder circuits.   
> pi@eyepi:~ $ powerboard.py but=17  
> led=None but=17 lbo=None  

Or 
> pi@eyepi:~ $ powerboard.py led=27    
> led=27 but=None lbo=None   
> None  

 Or  
> pi@eyepi:~ $ powerboard.py but=26   
> led=None but=None lbo=26  
> None  
> lbo: checking for low battery output signal from pin 26, 2020-09-08 21:57:56.362830   
> lbo: current LBO reading: 1  

You can also run custom commands (as shell scripts) in response to button clicks like this:
> pi@eyespy:~ $ cat single-click-cmd.sh   
> #!/bin/sh  
>   
> echo SINGLE CLICK!  
> pi@eyespy:~ $ powerboard.py short=/home/pi/single-click-cmd.sh  
> led=27 but=17 lbo=26  
> None  
> lbo: checking for low battery output signal from pin 26, 2020-09-08 22:29:14.857568  
> lbo: current LBO reading: 1  

Single button press  
> running /home/pi/single-click-cmd.sh  
> SINGLE CLICK!  

Single button press  
> running /home/pi/single-click-cmd.sh  
> SINGLE CLICK!  

Single button press  
> running /home/pi/single-click-cmd.sh  
> SINGLE CLICK!  

You can also define scripts to run for double clicks ("double=.../script"), triple clicks ("triple=.../script"), and short single clicks ("short=.../script"), and long single clicks ("long=.../script").  

Note that if you hold the button down for several seconds, the LED will start flashing. This indicates to you that you've held it long enough to count as a a long single click.  

The default grace period between the lbo pin going low, and the shutdown command being given, is 60 seconds. You can change the grace period to 30, for example, by providing "grace=30" on the command line.

You can also have the LED flash briefly whenever the button is pressed by providing "ackpress" on the command line. And by providing "testled", the program will flash the LED at startup, so you can be sure whether the LED is working and/or the program has started successfully (good for headless applications.) Finally, "activehigh" tells the program the LED to bring the led pin high to turn on the LED. This is typical, and the default behavior. Putting "activelow" on the command line will instead tell the program to bring the pin low to activate the LED.

