## Prerequisites

   A raspberry-pi-unit, with an appropriate linux-based OS installed.   
   Raspbian (https://www.raspberrypi.org/downloads/raspbian/) is the de-facto choice of OS.

## Provisioning Details

* **Provisioning-Id** 
 
  MAC-Address of interface **eth0** in small-letters, as displayed by running the command **ifconfig** on the raspberry-pi-unit.

* **Provisioning-Activation-Key**

  **test**

* **Provisioning via SMS**

  Not required

## Preparing USB-port for serial-communication via RS232 on raspberry-pi-unit

1. Initially, ensure that the energy-meter USB is not attached.
Then attach the energy-meter USB, and immediately run the following command :   

   **dmesg**

   In it, somewhere in the last 10 lines, there would be a line saying something like 

   **pl2303 converter now attached to /dev/ttyUSB1**

   The converter can be anything (not necessarily pl2303).
   The USB-path can be anything of the form /dev/ttyUSBn, where “n” can be any number.


2. Run the following command, with the energy-meter USB attached ::

   **lsusb**

   Let the output be ::

   **Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub**     
   **Bus 001 Device 010: ID 0403:6001 FTDI FT232 USB-Serial (UART) IC**        
   **Bus 001 Device 005: ID 0402:5632 ALi Corp. USB 2.0 Host-to-Host Link**       


3. Also, let the USB identifier be /dev/ttyUSB1 (as determined from step 1 from dmesg output) ::
So, run the following ::

   **udevadm info -a -n /dev/ttyUSB1 | grep '{serial}' | head -n1**

   Let the output be

   **ATTRS{serial}=="A6008isP"**


4. Run the following command, with the the energy-meter USB removed ::

   **lsusb**

   Let the output be ::

   **Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub**     
   **Bus 001 Device 005: ID 0402:5632 ALi Corp. USB 2.0 Host-to-Host Link**      


5. There must be a difference of exactly one line in the outputs of 2. and 4.
Identify that line.

   In the above case, the differentiating-line is ::

   **Bus 001 Device 010: ID 0403:6001 FTDI FT232 USB-Serial (UART) IC**


6. Run the following commands ::

   **sudo touch /etc/udev/rules.d/99-usb-serial.rules**      
   **sudo chmod 777 /etc/udev/rules.d/99-usb-serial.rules**      


7. Add the following line in the file /etc/udev/rules.d/99-usb-serial.rules. _**Make sure this text is written in a single line only in the file**_.

   SUBSYSTEM=="tty", ATTRS{idVendor}=="**0403**", ATTRS{idProduct}=="**6001**", ATTRS{serial}=="**A6008isP**", SYMLINK+="ttyUSB0"

   The values for the bolded-variables, will be as per the outputs in the previous commands.


8. Reboot the machine


## Installing the binary on raspberry-pi-unit

1. Run the following commands
 
   **sudo apt-get update**      
   **sudo apt-get -y install git**       
   **git clone git@github.com:ioEYE/ioeye-raspberrypi.git**

   _At this point, if a permission-denied error is obtained, add the system ssh-key on github, as per [this](https://github.com/ioEYE/ioeye-docs/wiki/Adding-SSH-Key-on-Github)_, and then retry the above **git clone** command.
        
   **cd ioeye-raspberrypi**         
   **ls -lrth ioeye_pi_***

   The last command would display the latest binary to be installed.      
   At the time of writing this, the file name is **ioeye_pi_11.9.0_11.9.0**

2. Finally, run the following commands ::

   **sh setup.sh ioeye_pi_11.9.0_11.9.0**       
   **sudo reboot**

3. Upon reboot, run

   **tail -f /home/sensegrow/instamsg.log**   

   Running logs should be seen by the use of tail command.


## Post-Steps

Once the device comes online, fill in the following parameters, and restart whenever mentioned


1. **NUM_PORTS_IN_USE**

   Initially **0**    
   Change it to **1**

   Do **Restart Client**


2. **PORT_1_TYPE**

   Initially empty.

   * If the end-device works over Modbus-RTU, leave the field empty.     
   * If the end-device works over Modbus-TCP, fill **wifi** in this field.        
   * If the end-device works over a protocol that responds via a delimiter, leave the field empty.

3. **PORT_1_COMMANDS**

   Initially empty.    
   Fill in comma-separated stringified-hex commands to be fired on serial-port.


4. **PORT_1_SERIAL_PARAMS**

   Initially empty.

   This specifies the baud-rate etc. of serial-port, over which all communication will occur.

   The format is ::   
   **baud,parity,odd-parity,chars,blocking,two-stop-bits,hw-control**

   For example, some value-examples ::

   9600 baud,   8 bit, no-parity,   1 stop-bit    =>    **9600,0,0,8,1,0,0**            
   115200 baud, 7 bit, even-parity, 2 stop-bits   =>    **115200,1,0,7,1,1,0**            
   384000 baud, 8 bit, odd-parity,  1 stop-bit    =>    **384000,1,1,8,1,0,0**                    


   * If the end-device works over Modbus-RTU, fill the field as described above.     
   * If the end-device works over Modbus-TCP, leave the field empty.        
   * If the end-device works over a protocol that responds via a delimiter, fill the field as described above.


5. **PORT_1_SERIAL_DELIMITER**

   Initially empty.

   * If the end-device works over Modbus-RTU, leave the field empty.     
   * If the end-device works over Modbus-TCP, leave the field empty.        
   * If the end-device works over a protocol that responds via a delimiter, fill in the decimal-value of the
delimiter-value. For example, if the command-response is of the type 01020D0A, this
field should be set to **10** (decimal equivalent of 0A).


   Do **Restart Client**



