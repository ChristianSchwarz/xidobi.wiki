#summary Compatible operating systems, devices and software.

# Operating systems #

We have tested xidobi on the following operating systems:

| *Operating system* | *Compatible*                                   | *Known issues*                 |
|--------------------|------------------------------------------------|--------------------------------|
| Windows 8          | not tested yet                                 | none                           |
| Windows 7          | *yes*, fully tested                            | none |
| Windows XP         | *yes*, fully tested | none |

## Virtual serial ports ##

We have tested xidobi with the following virtual devices and software ports.

###  Serial over LAN  ###
||<img src="http://www.vscom.de/images/658_small_list.jpg" height="40"/>|
| -------------|-------- |
| *Manufacturer-Device* | [VSCOM NetCOM Mini](http://vscom.de/658.htm) |
| *Compatible* | yes |
| *Known issues* | none |

||<img src="http://www.lantronix.com/images/IMG_xport.jpg" height="40"/>|
| -------------|-------- |
| *Manufacturer-Device* | [Lantronix - XPort](http://www.lantronix.com/support/downloads/?p=XPORT) |
| *Compatible* | yes |
| *Known issues* | none |

### Serial over USB ###

|Chipset: PROLIFIC PL-2303HX |<img src="http://www.digitus.info/typo3temp/pics/7319a5ee3c.jpg" height="40"/>|
| -------------|-------- |
| *Manufacturer-Device* | [DIGITUS DA-70145](http://www.digitus.info/en/products/archiv/digitus-usb-to-serial-adaptor-usb-11/) |
| *Compatible* | *limited* |
| *Known issues* | Sometimes blue screen under *Windows*, which is caused by a bug in the Prolific driver (please see [issue 13](ChristianSchwarz/xidobi/issues/13)). |


| Chipset: FTDI FT232RL  | <img src="http://www.digitus.info/typo3temp/pics/d64ef5bc80.jpg" height="40"/> |
| -------------|-------- |
| *Manufacturer-Device* | [DIGITUS DA-70157](http://www.digitus.info/en/products/accessories/adapter-and-converter/usb-to-serial-adaptor-usb-20-da-70157/) | 
| *Compatible* | *limited* |
| *Known issues* | Sometimes hangs, when the connection is closed under *Windows*, which is a bug in the FTDI driver (please see [issue 14](ChristianSchwarz/xidobi/issues/14)). Unplugging the USB device usually helps. |


| Serial Port Emulator  | [com0com](http://sourceforge.net/projects/com0com/) |  | |not tested yet  | Windows            | |none   |
| Serial over LAN | [com2tcp](http://sourceforge.net/projects/com0com/files/com2tcp/) | | |not tested yet  | Windows            | |none   |

_^1^ Problems are related to the glitches of the drivers or various malfunctions of the devices._

