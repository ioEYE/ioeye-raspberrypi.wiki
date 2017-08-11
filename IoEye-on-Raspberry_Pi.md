# Assumptions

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