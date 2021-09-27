### My setup:  
1090mhz PCB antenna  
https://www.ebay.com/itm/174223167764  
$9  

FlightAware Pro Plus stick  
https://www.ebay.com/itm/371774565983/  
$40  

Raspberry pi zeroW/3/4   
$10-40  

LMR-400 SMA-M to SMA-M 25ft Antenna Cable  
https://www.ebay.com/itm/182997730626  
$37   

I have this setup to allow only the antenna to be outside. The pi and SDR are inside away from weather and dust.


### Software required:  
[Balena Etcher](https://www.balena.io/etcher/) 


[ADSB-X Image (currently 1.0.9)](https://www.adsbexchange.com/how-to-feed/adsbx-custom-pi-image/  )

Config files for [Lat/Lon/Alt](https://github.com/illiteratebeef/SDR-Resources/blob/master/adsb-config.txt), and [wifi creds.](https://github.com/illiteratebeef/SDR-Resources/blob/master/wpa_supplicant.conf)   
(important changes required are denoted in all caps)


### Installing image:
After installing Etcher, open it, connect and select your SD card, select the ADSB-X image, and click Flash.  
After the image has been flashed, you should have a new drive on your computer with lots of assorted files. Modify the adsb-config.txt and wpa_supplicants.conf files and drop them into the top level directory on the drive.  
Eject the SD card, put it in the pi, and plug everything in.  
Log into your router using the URL and credentials on the router. Look for a way to identify devices connected to wifi on your router. It should be named "adsbexchange". Write down the IP address given, then put it into a browser.  
Selecting "1090 (default)" is the real-time overview map, selecting layers top-right-ish lets you change the mapping used and add weather radar. Important keyboard shortcuts are "T" for tracks (shows track for all aircraft you're seeing), and "P" for persistence (shows planes and tracks after they've gone out of view).



