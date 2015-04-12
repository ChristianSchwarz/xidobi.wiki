#summary Compatible operating systems, devices and software.

== Operating systems ==

We have tested xidobi on the following operating systems:

| *Operating system* | *Compatible*                                   | *Known issues*                 |
|--------------------|------------------------------------------------|--------------------------------|
| Windows 8          | <font color="gray">not tested yet</font>       | <font color="gray">none</font> |
| Windows 7          | *<font color="green">yes</font>*, fully tested | <font color="gray">none</font> |
| Windows XP         | *<font color="green">yes</font>*, fully tested | <font color="gray">none</font> |

== Virtual serial ports ==

We have tested xidobi with the following virtual devices and software ports.

|| *Type*           || *Manufacturer-Device* ||                                     || *Compatible*                              || *Operating systems* || *Known issues*                 ||
|| Serial over LAN  ||  [http://vscom.de/658.htm VSCOM - NetCOM Mini] || <img src="http://www.vscom.de/images/658_small_list.jpg" height="40"/>             || *<font color="green">yes</font>* || Windows 7, XP || <font color="gray">none</font> ||
|| Serial over LAN  || [http://www.lantronix.com/support/downloads/?p=XPORT Lantronix - XPort] || <img src="http://www.lantronix.com/images/IMG_xport.jpg" height="40"/> || *<font color="green">yes</font>*  || Windows 7, XP ||<font color="gray">none</font> ||
|| USB to Serial <br/><font color="gray">Chipset: PROLIFIC PL-2303HX<font/> || [http://www.digitus.info/en/products/archiv/digitus-usb-to-serial-adaptor-usb-11/ DIGITUS DA-70145] || <img src="http://www.digitus.info/typo3temp/pics/7319a5ee3c.jpg" height="40"/> ||  *<font color="orange">limited</font>* _^1^_  || Windows 7, XP  || Sometimes blue screen under *Windows*, which is caused by a bug in the Prolific driver (please see issue 13). ||
|| USB to Serial <br/><font color="gray">Chipset: FTDI FT232RL<font/>  || [http://www.digitus.info/en/products/accessories/adapter-and-converter/usb-to-serial-adaptor-usb-20-da-70157/ DIGITUS DA-70157] || <img src="http://www.digitus.info/typo3temp/pics/d64ef5bc80.jpg" height="40"/> ||  *<font color="orange">limited</font>* _^1^_  || Windows 7, XP || Sometimes hangs, when the connection is closed under *Windows*, which is a bug in the FTDI driver (please see issue 14). Unplugging the USB device usually helps. ||
|| Serial Port Emulator  || [http://sourceforge.net/projects/com0com/ com0com] ||  || <font color="gray">not tested yet</font>  || Windows            || <font color="gray">none</font>   ||
|| Serial over LAN || [http://sourceforge.net/projects/com0com/files/com2tcp/ com2tcp] || || <font color="gray">not tested yet</font>  || Windows            || <font color="gray">none</font>   ||

_^1^ Problems are related to the glitches of the drivers or various malfunctions of the devices._

