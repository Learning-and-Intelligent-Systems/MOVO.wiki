We connect MOVO with shakey via an external Wifi adapter [TP-Link Archer T9UH AC1900](https://www.amazon.com/dp/B01GE9QS0G/ref=twister_B078HCN1YG?_encoding=UTF8&psc=1). The driver for this device can be found at [this link](https://www.tp-link.com/en/download/Archer-T9UH_V1.html#Driver). The installation guide is available [here](https://static.tp-link.com/2018/201805/20180508/Installation%20Guide%20for%20Linux.pdf).

If we restart Shakey, the driver may need to reenact again. The following approach should work:

`su admin1`

type the password of admin1 

`cd /home/admin1/Software/usb_wifi/T9UH_linux_v4.3.21.1_24835.20171031`

`make clean`

`make`

`sudo cp 8814au.ko /lib/modules/4.4.0-131-generic/kernel/drivers/net/wireless/`

`sudo depmod –a`

`sudo modprobe 8814au`
