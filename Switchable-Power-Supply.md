To switch the power for the Raspberry Pi on/off, a p-channel FET (e.g. [NDP6020P](https://solarbotics.com/download.php?file=2205)) shall be used.

* [Some information on p-channel FET (german)](http://www.sprut.de/electronic/switch/pkanal/pkanal.html)


As the Raspberry Pi shall be switched on by an external switch, but the Raspberry Pi shall keep it solf powered, a NOR gate (e.g. [74HCT02N](http://www.nxp.com/documents/data_sheet/74HC_HCT02.pdf)) can be used to combine the two signals (switch and Raspberry Pi).