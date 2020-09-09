Library to handle double and triple button presses, as well as short, medium, and long single presses, of a tactile button on a Raspberry Pi. Requires the gpiozero library.

The python file has a __main__ section that can be used to test the code. It defaults to testing a button on GPIO pin 19 (for prehistoric reasons). But you can put as many GPIO pin numbers on the command line, and it will create a multibutton object and thread for each one.

Here's the output of the __main__ test using pin 17, with "wall" commands removed from the output:  

> pi@eyespy:~ $ multibutton.py 17  
> pin 17  
> ready to test: [<multibutton pin 17>]  
> button on pin 17 short-pressed 1 times  
> button on pin 17 short-pressed 2 times  
> button on pin 17 medium-pressed 1 times  
> button on pin 17 medium-pressed 2 times  
> Long hold alert for pin 17  
> button on pin 17 long-pressed 1 times  
> Long hold alert for pin 17  
> button on pin 17 long-pressed 2 times  
> button on pin 17 double-pressed 1 times  
> button on pin 17 double-pressed 2 times  
> button on pin 17 triple-pressed 1 times  
> button on pin 17 triple-pressed 2 times  
> button on pin 17 short-pressed 3 times  

For a time there was) a bug in gpiozero where the gpiozero.Button code didn't handle pull_up=True correctly. multibutton works around this when multibutton.PULLDOWN_WORKAROUND is set to True (assuming you pas pull_up=False to multibutton). It is False by default.

