# DOCUMENTATION

## Table of Contents
***
1. Introduction
2. Useage
3. Maintainence
4. References

## 1. Introduction
***

**Unboxing**
Every Digital Drop (DD) kit comes with two parts (outside of paper material) in every package: A main unit and A 5gb MicroSD Card. It is entirely possible for the end user to expand the memory. 

**Assembly**
The DD has three ports for data interaction and one for memory. DD takes MicroSD cards as non-volatile memory and detects the cards on insertion. As for interaction there is one LAN Port, one Micro USB ,and one USB-A port. Inside the casing is the main controller unit.

## 2. Useage
***

**First startup**

NOTE: All interaction with the DD post start is through the touchscreen interface after initial startup.

Connect to the DD through one of the following methods:

>**Physical Connection** - From your computer, connect to the device with a USB-A or Micro USB(whichever is on hand). From there use the DD Software (included in package) to install the suite. After installation is complete open the DD Studio, under _New_ choose the _Add User_ option and insert credentials. After input is complete be sure to disconnect and reconnect the device and then follow the DD firmware prompts to login to the device. Note: Test wireless and wired logging in.

>**WiFi** - From either a Computer or mobile device (phone or tablet) connect to the DD through your WiFi and start the DD Studio or the DD App (if using mobile) and connect the two devices. From there click _New_  and choose the _Add User_ option then insert credentials. After input is complete login to the device. Note: Test wireless and wired logging in.

>**Bluetooth** - From a mobile device use the DD App to login to the device. Set up an account with the  __Add User__ button.  Fill out user prompts and then log in to the device .NOTE: Your mobile device will be paired as the "administrator" with this DD, remember this when setting up mobile for the first time. 

**Adding users**) After setting up your Administrator, the first user, new users can be added with the same method as used for setting up the first user. New users will be identified with a triangle next to their name while admins will be identified with a shield.

**Writing notes**) When leaving notes, use one of your preferred methods of logging into the device. From there you should have an option __Journal__ under this tab click "New Note" and a prompt for subject and body will be brought to attention. Written notes can be saved with the _Save Note_ button and will be output to the Arduino.

**Pull Region Data**) From preferred login method of choice login to the device. There should be a prompt to _Get Location_. Selecting so with touch will output a map with current coordinates (Latitude, Longitude)

## 3. Maintenance 
***

**Parts** -
The core of the DD is based on an Arduino Yun[1]. It's second piece is a Touchscreen shield. Damage to either parts will compromise the system and repair of both parts is outside the scope of this manual.

**Battery/Power** -
DD supports the use of backup battery sources. In kit is a ALLPOWERS™ 10000MaH backup battery[2] that holds charge for atleast 6 - 8 hours if unmolested. The DD requires at least 5 volts 1 amps of power for startup. Amps above 2.1A is not suggested for operation. 

**Memory** -
DD comes with 64 MB of DDR2 RAM and 16 MB of memory. This is augmented with 2 gb of MicroSD[3] memory for storage and can be expanded by unseating the SD Card and replacing it. The DD requires an SD card to function correctly of at least 1GB for the firmware. CAUTION: Do not remove SD cards during operation to avoid data corruption.

## 4.References 
***

1) http://arduino.cc/
 
2) http://www.allpowers.net/
 
3) https://www.sdcard.org/
