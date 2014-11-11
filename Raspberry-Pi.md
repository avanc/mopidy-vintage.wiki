## Controlling GPIOs from Python
A useful Python module exists to control the GPIOs.
https://aur.archlinux.org/packages/py/python2-raspberry-gpio/python2-raspberry-gpio.tar.gz

Unfortunately, this module needs root privileges at it directly accesses the GPIO via _/dev/ram_.