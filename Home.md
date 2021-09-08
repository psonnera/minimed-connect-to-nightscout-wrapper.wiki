# How to run minimed-connect-to-nightscout-wrapper  from a Raspberry Pi instead of a PC

</br>

NOTE: This has been successfully tested for non-US CareLink servers and failed with 770/780G pumps.

Consider using an easier solution like a [private xDrip+ version](https://github.com/benceszasz/xDripCareLinkFollower/releases).

</br>

## Why would you want to do this?

You have a fully functional [Nightscout](https://nightscout.github.io/) account getting [CGM data from CareLink](https://nightscout.github.io/uploader/setup/#medtronic-carelink) and you're having trouble or a complete loss of CGM data even if you still can see them in the [CareLink](https://carelink.minimed.eu/app/login) site.

This issue is due to the fact that Medtronic probably blacklisted Heroku and won't allow it to pull data anymore from CareLink.

Installing this app on a Raspberry Pi allows the system to pull data from a private IP (your home Wi-Fi for example) that is not blacklisted. Make sure only one device is enabled, and **make sure mmconnect is disabled in Heroku**.

This is how to find it and remove it from ENABLE.

<img src="./img/Raspi31.png" style="zoom:80%;" />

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

<img src="./img/PI00.jpg" style="zoom:30%;" />

Place the Raspberry Pi in its case.

<img src="./img/PI01.jpg" style="zoom:30%;" />

Add the HDMI and USB cables, connect them to the keyboard and screen (mind the USB plug, keyboard/mouse is the middle one).

Connect the USB charger plug to power it up and wait for the full graphic interface to display.

<img src="./img/PI02.jpg" style="zoom:30%;" />

Click next through the following screens, use the Tab key to change selections and Space to select.

Set your keyboard is necessary, change the default password to something you'll remember (make it simple so that you'll manage to type it with a different language keyboard), for example `Nightscout`, Next, Next, you can Skip network if you wish to connect it later, Skip software update if you don't want to do it (not mandatory), and finally Done! 

Press simultaneously Ctrl-Alt-T to open a terminal window.

Enter the `sudo raspi-config` command to open the Configuration Tool. Move up and down with the arrows, select with Enter and Back or cancel with Esc. 

<img src="./img/Raspi02.jpg" style="zoom:50%;" />

Select 1 `System Options`

<img src="./img/Raspi01.png" style="zoom:80%;" />

Select S1 `Wireless LAN`

<img src="./img/Raspi03.png" style="zoom:80%;" />

Enter your Wi-Fi name (SSID) and password.

***Optional:***

*Once done, back to the main menu, select again 1 `System Options` then S4 `Hostname` change your Raspberry computer name to something you like or `mmconnect` for example. Make it short, only letters and numbers.*

<img src="./img/Raspi08.png" style="zoom:80%;" />

Back to the main menu, select again 1 `System Options` then S5 `Boot/Auto Login` 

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

*Note: In the example below the Raspberry is named mmconnect, default is raspberrypi.*

<img src="./img/Raspi13.png" style="zoom:90%;" />

</br>

## Remote connection

You can continue working on the keyboard or use a computer/tablet/phone to connect to your Raspberry Pi.

With a Windows computer you need something like PuTTY (freeware). https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

You can also continue with your phone (not recommended during the installation phase) with Terminus. https://termius.com/

</br>

## Install Git and clone the project

**This is optional**  
In the terminal enter the command `sudo apt-get update`

<img src="./img/Raspi14.png" style="zoom:90%;" />

**This is optional**  
Then update your device with `sudo apt-get dist-upgrade`.

<img src="./img/Raspi21.png" style="zoom:90%;" />

------

**All mandatory starting from here**  
Then `sudo apt install git`

<img src="./img/Raspi15.png" style="zoom:90%;" />

Now clone the repository with `git clone https://github.com/psonnera/minimed-connect-to-nightscout-wrapper`

<img src="./img/Raspi16.png" style="zoom:90%;" />

*Note: all credits go to the author of the project https://github.com/FredMK*

</br>

## Install node.js and npm

In the terminal enter the command `wget https://nodejs.org/dist/v10.23.2/node-v10.23.2-linux-armv6l.tar.gz`

<img src="./img/Raspi17.png" style="zoom:90%;" />

Once complete enter `tar -xzf node-v10.23.2-linux-armv6l.tar.gz`

Then type `cd node` and press the Tab key to autofill to `cd node-v10.23.2-linux-armv6l/` Enter

<img src="./img/Raspi18.png" style="zoom:90%;" />

Finally enter `sudo cp -R * /usr/local/` and check with the command `node -v` 

<img src="./img/Raspi20.png" style="zoom:90%;" />

</br>

## Setup the program

In the terminal enter `cd ../mini` and then press the Tab key (to autocomplete the full name `minimed-connect-to-nightscout-wrapper`) then Enter.

Finally enter the command `npm install` 

<img src="./img/Raspi19.png" style="zoom:90%;" />

</br>

## Configure it

In the terminal enter `nano .env` and modify the contents to match your accounts.

If required, select nano as the default editor entering 1.

<img src="./img/Raspi25.png" style="zoom:90%;" />

Replace the information with your actual login and password for CareLink and API secret and site name for Nightscout.

<img src="./img/Raspi22.png" style="zoom:90%;" />

Once done press Control-O then Enter to save the updated file.

<img src="./img/Raspi23.png" style="zoom:90%;" />

Then press Control-X to exit the editor.

</br>

## Test it

In the terminal enter `node run.js`

If no error message shows up, open your Nightscout site and wait to data to show up (you disabled mmconnect as written above didn't you? Else that won't work.)

<img src="./img/Raspi28.png" style="zoom:90%;" />

If you have data in Nightscout, press Ctrl-C to interrupt it and move to the next step to automate startup.

<img src="./img/Raspi29.png" style="zoom:75%;" />

</br>

## Make it start automatically

In the terminal enter `sudo crontab -e` and add the following line at the bottom of the file:

`@reboot sudo /home/pi/minimed.sh`

<img src="./img/Raspi24.png" style="zoom:90%;" />

Control-O, Enter to save, Control-X to exit

In the terminal enter `cd` to go to your home directory.

Then enter `nano minimed.sh`

<img src="./img/Raspi26.png" style="zoom:90%;" />

Write the following lines in the file:

```
cd /home/pi/minimed-connect-to-nightscout-wrapper
node run.js&
```

<img src="./img/Raspi27.png" style="zoom:90%;" />

Control-O, Enter to save, Control-X to exit

In the terminal enter `chmod 777 minimed.sh` 

Restart your Raspberry to verify automatic startup is working: enter this command: `sudo reboot` 

Wait 5/10 minutes and check data updates in Nightscout.

<img src="./img/Raspi30.png" style="zoom:90%;" />

</br>

## How to power down and restart

If you need to unplug your Raspberry it is strongly recommended that you shut down the system in order to avoid filesystem corruption and failure to reboot. The device will boot-up by itself when plugged.

`sudo shutdown` 

If you stop receiving data, reboot the device with the command: `sudo reboot` 

</br>

Don't hesitate to file an issue https://github.com/psonnera/minimed-connect-to-nightscout-wrapper/issues