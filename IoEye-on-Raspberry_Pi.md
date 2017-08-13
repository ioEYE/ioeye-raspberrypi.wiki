# Setting up ioeye-client on Raspberry-Pi

## Preparing USB-port for serial-communication via RS232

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


7. Add the following line in the file /etc/udev/rules.d/99-usb-serial.rules

**SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="A6008isP", SYMLINK+="ttyUSB0"**

The values for the bolded-variables, will be as per the outputs in the previous commands.


8. Reboot the machine


It is assumed that the reader is familiar with the working of raspberry-pi in general, and the main purpose of landing here is to identifiy how to install the ioeye-binary.

If starting from absolute scratch on raspberry-pi, please consult [this](https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit#heading=h.30j0zll).

# Terminologies

* _device_ is the raspberry-pi unit.

# Steps to install IoEye-binary

* Setup the usb-port on the _device_, as detailed [here](https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit#heading=h.tyjcwt)

* On the _device_, run the following commands
                      
  * **git clone https://github.com/InstaMsg/instamsg-c.git**         
  * **cd instamsg-c/setups/pi**
  * **ls -lrth energy-meter_pi_***

* The last command would display the latest binary to be installed. At the time of writing this, the file name is **energy-meter_pi_6.4.0_6.4.0**

* Finally, run the following command (on the _base-machine_)

  * **sh setup.sh energy-meter_pi_6.4.0_6.4.0**

* Reboot the _device_.

* Perform the post-steps, as described [here](https://docs.google.com/document/d/1hDlUClluaITZNJVYW8COJjAQUIkIVxxEh28ng4ZEQec/edit#heading=h.ra4skug8wz4f).