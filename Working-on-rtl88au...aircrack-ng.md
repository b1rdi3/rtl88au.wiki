Was having lots of trouble with the realtek-rtl88xxau-dkms solution posted (https://github.com/n0ss/realtek-rtl88xxau-dkms), and did a little more working. This has been the most stable for me, at the moment. Hope it helps.

#step one - review chipset specs inside the adapter and usb interface setting
#https://www.alfa.com.tw/products/awus036ac?variant=36473965838408

Adapter: AWUS036AC
Chipset: RTL8812Au
Interface: USB 3.0

Kali VM settings:
//select USB 3.x for controller

#Inside Kali VM like all things for whatever sassy reason, 
//apt-get update && apt-get upgrade

#FOR REFERENCE
//if you want, here's the driver file from OEM, https://files.alfa.com.tw/?dir=%5B1%5D%20WiFi%20USB%20adapter/AWUS036AC/Linux
//but the makefile did not cooperate #two warnings processed as errors

#sudo
#download apt-get packages and install needed linux headers to support driver pkg
//apt-get install build-essentials dkms

#In browser:
//http.kali.org/kali/pool/main/l/linux/
#download
//linux-kbuild-5.15_5.15.15-1kali2_amd64.deb
//linux-headers-5.15.0-kali3-common_5.15.15-1kali2_all.deb 
//linux-headers-5.15.0-kali3-amd64_5.15.15-1kali2_amd64.deb
#install each package individually
//dpkg -i [#.deb package]

#git pull
#apt-get install git //if you dont already have it
//git clone https://github.com/aircrack-ng/rtl8812au
//cd rtl8812au
//make && make install

#for the love of everything dont forget to reboot
//reboot

#check on login
//ifconfig (or iwconfig)

##In pure linux fashion, this will work until it wont##




