Welcome to the RPiIoT wiki!
* [powerboard.py](./powerboard.py) - Primarily used as a command-line tool that implements the algorithm described above. Needs a little work before it can be used as a module.
* [multibutton.py](./multibutton.py) - Button class that lets you register callbacks for single clicks, double clicks, short clicks, and long clicks.
* [lbo.py](./lbo.py) - Threaded class that monitors a GPIO port. When the port is high, assume battery is OK. When port goes low, assumes that battery power level has gone too low. It will wait some grace period time before executing the shutdown command. If the port goes high again during the grace period, the shutdown countdown is cancelled. If when the code is first run the port is not high, the monitor thread will exit, assuming the unit is not being run off of a battery.
* [netinfo.py](./netinfo.py) - Various utility functions to check network configuration and state.
* [netctrl.py](./netctrl.py) - Various utility functions to change network configuration and state.
* [wall.py](./wall.py) - A class that wraps around the classic Unix "wall" command, including an option to pop-up a message in an X-WIndows environment.
* [kvgetopts.py](./kvgetopts.py) - key value pair based command line options parser.  