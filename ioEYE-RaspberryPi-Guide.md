## Description
This is a reference guide for ioEYE raspberry-pi client.

### Step 1: Boot Up and Connect to the Raspberry Pi

You’ll need a Raspberry Pi with the right SD card, cables, power supply, Internet connection, and peripherals. Raspberry Pi has a great [quick start guide](https://www.raspberrypi.org/help/quick-start-guide/) on it’s website that outlines all of these requirements in more detail.

### Step 2: Create an InstaMsg account
Next you'll have to [create an InstaMsg account](https://platform.instamsg.io/signup), if you don't already have one , and follow [these steps](http://instamsg.io/docs/quick-start) to get your `client_id` & `client_auth_token` .

### Step 3: Clone ioeye-raspberrypi code
clone ioeye-raspberrypi code using `git clone https://github.com/ioEYE/ioeye-raspberrypi.git` <br/>
or you can simply download zip from [here](https://github.com/ioEYE/ioeye-raspberrypi/archive/master.zip)

### Step 4: Make changes in config.py file.
After getting ioeye-raspberrypi code, you need to make some changes in src/config.py file. <br/>
You need to change following settings according to your settings:
* Basic logging settings.
* Serial Port Settings
* GPIO Port Settings
* InstaMsg Client Details
* InstaMsg Publish/Subscribe Settings

### Step 5: Run ioeye.py file
After making changes in config.py simply run src/ioeye.py file as a sudo user, using `sudo python src/ioeye.py`

## Controlling Raspberry Pi using InstaMsg.
* **Reboot:** To reboot Raspberry Pi you need to send a `reboot` message from InstaMsg to `REBOOT_TOPIC `that is `your_client_id/system/reboot`

* **Controlling GPIO ports:** To control a GPIO port you need to send a message from InstaMsg to `GPIO_Topic` that is `your_client_id/gpio` . Message should be in format of `gpio_port_number/value`.  <br/> E.g. Suppose you have set port number 21 as an output port in Raspberry Pi and a LED is connected to that port. If you want to turn on LED, you need to send `21/1` message from InstaMsg to `GPIO_Topic` and If you want to turn off LED, you need to send `21/0` message from InstaMsg to `GPIO_Topic`.