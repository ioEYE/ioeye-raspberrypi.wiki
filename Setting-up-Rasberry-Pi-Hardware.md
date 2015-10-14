# RASPBERRY PI B+ Configuration

In this document, we will discuss some of the basics that every new user will require to help you get up and running as quickly as possible. In order to do anything there are some essentials required:
1. Power Supply
2. SD Card
3. Operating System
4. Keyboard and Mouse
5. Cable for your choice of monitor or TV

### 1)    Power Supply
The power supply to power the Raspberry Pi has a micro USB connector; the requirement for the power supply is 5V and 700mA although it is recommended to use a 1.2A power supply especially if you will be connecting wireless devices or a Wi-Fi dongle.

### 2)    SD Card
We recommend an 8GB class 4 SD card 

### 3)    The Operating System
The Raspberry Pi Operating System is stored and ran from an SD Card. The SD card must be a minimum of 4GB though if you intend installing different operating systems or installing a media centre then we would recommend 8GB.
### 4)    Keyboard and Mouse
The Raspberry Pi uses the standard USB Keyboard and Mouse and will support some Wireless Keyboards and Mice though the use of a powered USB Hub.
### 5)    Cable to your choice of monitor or TV
The Raspberry Pi incorporates an on-board HDMI socket as well as an RCA video out and a 3.5mm audio jack output.
**Connecting to a TV**
If you are connecting to a TV then we recommend using the HDMI output, if this is supported on your TV (most modern TV’s do support HDMI). The HDMI output actually includes both the picture and the audio in one cable making it much simpler to connect just using a standard HDMI cable.
Connecting to a Monitor
The Raspberry Pi does not have VGA Analogue Output.  If the monitor has a HDMI input then the same cable as for the HDMI television can be used.
Unfortunately if the monitor is only VGA then a converter will be required as well as a VGA cable.

# NETWORK WIRING
The Raspberry Pi Model B has an integrated RJ45 Network connector which can be connected to a router using a standard Ethernet cable.
Alternatively wireless connection via Wi-Fi is possible using a USB Wi-Fi adapter.

# PLUGGING IN YOUR RASPBERRY PI

1. Before you plug anything into your Raspberry Pi, make sure that you have all the equipment listed above to hand. Then follow these instructions:
2. Begin by inserting your SD card into the SD card slot on the Raspberry Pi, which will only fit one way.
3. Next, plug in your USB keyboard and Mouse into the USB slots on the Raspberry Pi
4. Make sure that your monitor or TV is turned on, and that you have selected the right input (e.g. HDMI 1, DVI, etc)
5. Then connect your HDMI cable from your Raspberry Pi to your monitor or TV.
6. If you intend to connect your Raspberry Pi to the internet, plug in an Ethernet cable into the Ethernet port next to the USB ports, otherwise skip this step.
7. When you are happy that you have plugged in all the cables and SD card required, finally plug in the micro usb power supply. This action will turn on and boot your Raspberry Pi.
8. If this is the first time your Raspberry Pi and NOOBS SD card have been used, then you will have to select an operating system and configure it. 
9. To get started with Raspberry Pi you need an operating system. NOOBS (New Out Of the Box Software) is an easy operating system install manager for the Raspberry Pi.

# DOWNLOAD

Using a computer with an SD card reader, visit the [downloads](http://www.raspberrypi.org/downloads/) page.
Click on the Download ZIP button under ‘NOOBS (offline and network install)’, and select a folder to save it to.
Extract the files from the zip.

# FORMAT YOUR SD CARD

It is best to format your SD card before copying the NOOBS files onto it. To do this:
Visit the [SD Association's website](http://www.sdcard.org/) and download [SD Formatter 4.0](https://www.sdcard.org/downloads/formatter_4)for either Windows or Mac.
Follow the instructions to install the software.
Insert your SD card into the computer or laptop’s SD card reader and make a note of the drive letter allocated to it, e.g. G:/
In SD Formatter, select the drive letter for your SD card and format it.

# DRAG AND DROP NOOBS FILES
Once your SD card has been formatted, drag all the files in the extracted NOOBS folder and drop them onto the SD card drive.
The necessary files will then be transferred to your SD card.
When this process has finished, safely remove the SD card and insert it into your Raspberry Pi.

# FIRST BOOT
Plug in your keyboard, mouse and monitor cables.
Now plug in the USB power cable to your Pi.
Your Raspberry Pi will boot, and a window will appear with a list of different operating systems that you can install. We recommend that you use Raspbian – tick the box next to Raspbian and click on Install.
Raspbian will then run through its installation process. Note this can take a while.
When the install process has completed, the Raspberry Pi configuration menu (raspi-config) will load. You can exit this menu by using Tab on your keyboard to move to Finish.

# LOGGING IN AND ACCESSING THE GRAPHICAL USER INTERFACE

The default login for Raspbian is username pi with the password raspberry. Note you will not see any writing appear when you type the password. 
To load the graphical user interface type  startx.

# SETTING UP WATCHDOG

1. `$ sudo modprobe bcm2708_wdog`

2. `$ echo "bcm2708_wdog" | sudo tee -a /etc/modules`

3. `$ sudo apt-get install watchdog`

4. `$ sudo update-rc.d watchdog defaults`

5. Configure the watchdog daemon. Open /etc/watchdog.conf:
   `$ sudo nano /etc/watchdog.conf`

6. Uncomment the line that starts with `#watchdog-device `by removing the hash (#) to enable the watchdog daemon to use the watchdog device.

7. Uncomment the line that says `#max-load-1 = 24 `by removing the hash symbol to reboot the device if the load goes over 24 over 1 minute. A load of 25 of one minute means that you would have needed 25 Raspberry Pis to complete that task in 1 minute. You may tweak this value to your liking.

8. Start the watchdog daemon
   `$ sudo /etc/init.d/watchdog start`

# SETUP LOGROTATE

1. `sudo nano /etc/logrotate.conf`
2. Change weekly to daily and rotate 4 to rotate 7. This means use a new log file every day and 7 days’ worth of logging would be kept.
3. Restart the system

SETUP NTP CLIENT
================


# CONFIGURING IOEYE

Changes in config.py 
Enter IMEI here:
IMEI   =   ' ----------------'
Get IMEI number using following command:
cat /proc/cpuinfo
Enter Serial polling interval here:
             SERIAL_POLLING_INTERVAL = 60       # In seconds. Should be greater than 9
Enter Serial commands here:
            serial_cmd_list = []
            serial_cmd_list.append(['\x00\x00', '\x01\x03\x00\x00\x00\x0C\x45\xCF'])        # Enter your serial commands
            serial_cmd_list.append(['\x00\x14', '\x01\x03\x00\x14\x00\x0A\x85\xC9'])        # Enter your serial commands
Enter following details:
             ####### InstaMsg Client Details ###########
             ClientId = "your_client_id"                               # Enter your client_id here
             AuthToken = "your_client_auth_token"           # Enter your client_auth_token here

Code Upload
Make a folder on the desktop named ‘Code’
Copy  envirologicIQ MINI LAN code to ‘Code’ folder using a USB:
List of Files:
ioeye.py
instamsg.py
config.py
instamsg-raspberrypi.sh
In case you are copying the files to any other location please specify the path in ‘instamsg.py’ as required:
 
              SCRIPT_LOCATION =/home/pi/Desktop/Code/ioeye.py                               ###Default

Open Terminal on Raspberry Pi

Send following commands: 
cd /home/pi/Desktop
sudo cp instamsg-raspberrypi.sh /etc/init.d
sudo apt-get install openssl                                                  ###(Before starting install OpenSSL) 
sudo apt-get install python-openssl                                     ###(InstallpyOpenSSL

To find out the port name, we need to run this command in terminal without usb-serial plugged in:
                          ls /dev/tty* 
           Now plug in your usb-serial cable and run the command again. If a new name appears, then this is the name of the port that your end device is connected to.
          Please ensure that it is connected to USB0 or else you need to change port setting in config.py here:
           serial_port = {'port' : '/dev/ttyUSB0', #port number /dev/ttyUSB0 ,/dev/ttyUSB1…

Make the file executable: 
sudo chmod 777 /etc/init.d/instamsg-raspberrypi.sh

Now tell your pi to run this script at boot: 
sudo update-rc.d -f instamsg-raspberrypi.sh start 4 
(Note: You can safely ignore the "missing LSB tags" warning.)

Try running script using following command:
python /home/pi/Desktop/Code/ioeye.py

Once script is run successfully, connect your end device & you can view the data on ioeye platform.










