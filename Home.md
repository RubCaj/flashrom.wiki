# The newest tag of flashrom is 1955 you can receive it with: (Date: 01/16/2017)

`cd /any/path/you/like`

`svn co -r 1955 https://code.coreboot.org/svn/flashrom/tags/0.9.9/ rev_1955`
 
 you receive "only" the newest flashrom source revision 1955 in the path 
 "/any/path/you/like/rev_1955"

`cd /any/path/you/like/rev_1955`

`make`

`make install`

and you will receive 

`flashrom`

> root@DT-166:/# flashrom
> flashrom v0.9.9-r1955 on Linux 3.16.0-4-586 (i586)
> flashrom is free software, get the source code at https://flashrom.org

> Please select a programmer with the --programmer parameter.
> Previously this was not necessary because there was a default set.
> To choose the mainboard of this computer use 'internal'. Valid choices are:
> internal, dummy, nic3com, nicrealtek, gfxnvidia, drkaiser, satasii, atavia,
> it8212, ft2232_spi, serprog, buspirate_spi, dediprog, rayer_spi, pony_spi,
> nicintel, nicintel_spi, nicintel_eeprom, ogp_spi, satamv, linux_spi,
> usbblaster_spi, pickit2_spi, ch341a_spi.
> root@DT-166:/#

For me, ist is the ch341a_spi very important.
It's a very cheap and in my opinion well going programmer

Images later...




