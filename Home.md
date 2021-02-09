# How to run minimed-connect-to-nightscout-wrapper  from a Raspberry Pi instead of a PC

</br>

## What do you need

1. Wi-Fi access
   Your Raspberry Pi will have to access internet all the time if you want to see your BG from Minimed into Nightscout.
2. A Raspberry Pi
   The most cost-effective one is the Raspberry Pi Zero W bought as a kit with USB and HDMI adapters, heatsink, case and a programmed micro SD card. Example here: https://www.melopero.com/en/shop/raspberry-pi/kits/raspberry-pi-zero-w-kit-mz9/
3. An USB charger and an USB to micro-USB cable
   Your Raspberry will need to be powered-on all the time from the USB charger.
4. A monitor or a TV with an HDMI input, an HDMI cable and an USB keyboard.
   Since this is only required to setup Wi-Fi, you don't need to buy dedicated hardware. Once setup you won't need it anymore.
5. A computer (recommended) or a smartphone
   You might find it easier to be able to connect to the Raspberry without having to attach it to the monitor/TV and keyboard the rare times you'll need to reboot it or shut it down.

</br>

## If you don't have a preinstalled micro SD

Install Raspberry Pi OS Lite with Raspberry Pi Imager from here https://www.raspberrypi.org/software/

Select **PI OS Lite** (recommended)

<img src="./img/Raspi00.png" style="zoom:80%;" />

Your Raspberry will boot directly in terminal mode.

</br>

## Starting and configuring the Raspberry Pi

Place the SD card in the Raspberry Pi.

<img src="./img/PI00.jpg" style="zoom:50%;" />

Place the Raspberry Pi in its case.

<img src="./img/PI01.jpg" style="zoom:40%;" />

Add the HDMI and USB cables, connect them to the keyboard and screen.

Connect the USB charger plug to power it up and wait for the full graphic interface to display.

<img src="./img/PI02.jpg" style="zoom:30%;" />

Click next through the following screens, use the Tab key to change selections and Space to select.

Set your keyboard is necessary, change the default password to something you'll remember, for example `Nightscout`, Next, Next, you can Skip network if you wish to connect it later, Skip software update if you don't want to do it (not mandatory), and finally Done! 

Press simultaneously Ctrl-Alt-T to open a terminal window.

Enter the `sudo raspi-config` command to open the Configuration Tool. Move up and down with the arrows, select with Enter and Back or cancel with Esc. 

<img src="./img/Raspi02.jpg" style="zoom:50%;" />

Select 1 `System Options`

<img src="./img/Raspi01.png" style="zoom:80%;" />

Select S1 `Wireless LAN`

<img src="./img/Raspi03.png" style="zoom:80%;" />

Enter your Wi-Fi name (SSID) and password.

Once done, back to the main menu, select again 1 `System Options` then S4 `Hostname` change your Raspberry computer name to something you like or `mmconnect` for example. Make it short, only letters and numbers.

<img src="./img/Raspi08.png" style="zoom:80%;" />

Once done, back to the main menu, select again 1 `System Options` then S5 `Boot/Auto Login` 

<img src="./img/Raspi09.png" style="zoom:80%;" />

Select B2 `Console Autologin` 

<img src="./img/Raspi10.png" style="zoom:80%;" />

Once done, back to the main menu, select 3 `Interface Options`

<img src="./img/Raspi04.png" style="zoom:80%;" />

Select P2 `SSH`

<img src="./img/Raspi05.png" style="zoom:80%;" />

Enable SSH in order to be able to run commands remotely

<img src="./img/Raspi06.png" style="zoom:80%;" />

Once done select Finish.

<img src="./img/Raspi11.png" style="zoom:80%;" />

Reboot the Raspberry to validate your new settings.

<img src="./img/Raspi12.png" style="zoom:80%;" />

Wait until reboot is complete and login as `pi`, using your password.

<img src="./img/Raspi13.png" style="zoom:90%;" />

</br>

## Remote connection

You can continue working on the keyboard or use a computer/tablet/phone to connect to your Raspberry Pi.

With a Windows computer you need something like PuTTY (freeware). https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

You can also continue with your phone (not recommended during the installation phase) with Terminus. https://termius.com/

</br>

## Install Git and clone the project

You can continue working on the keyboard or use a computer/tablet/phone to connect to your Raspberry Pi.

With a Windows computer you need something like PuTTY (freeware). https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

You can also continue with your phone (not recommended during the installation phase) with Terminus. https://termius.com/

</br>

