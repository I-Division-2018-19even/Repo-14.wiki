# Gathering pertinent information



## sources
***

 

There are many sources regarding this project, but all the projects do not provide us with direct information required to build the rangoli drawing machine.

We have to extract required information from various projects.

for ex: we get the information on how to build the X-Y plotter framework for the rongoli dropper by surfing across various pages in the internet.
So we went through various projects and extracted the required information
### so the major sources for us were:

Yotube,internet,books,journals,DIY's,and some particular online sites


## Existing solutions
***
### The Rangavalli


![Fig[1]:The rangavalli machine](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/mainFrame.jpg)

_![Fig[2]: mechanisms of the movable body support](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/roller.jpg)_


### **Body and Frame of the X-Y plotter**
***
![X-Y plotter mechanism](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/crossOver.png)

The Rangavalli is  the machine which is designed to work outdoor on field, so while drawing the machine is as sturdy as possible. While making the Rangavalli the accuracy of the mechanism can be in the range of 5 to 7 mm.The X-Y mechanism is used, which is very accurate and uses two stepper motors, which in terms eases the programming and troubleshooting as well. By looking at the diagram which is included above is the red circle indicates the crossover of the timing belt which may cause the error.

### **construction of the machine**
***
![fig[4]:X-Y plotter mechanism](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/3dModel.jpg)

### **RAMBo**
***
![Fig [5]: RAMBo](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/Rambo-conn-all.jpg)

**Features**
***
Logic:

Arduino MEGA compatible Atmega2560 and Atmega32u2 processors are compatible with all RAMPS class firmware
Crystals for both usb and mcu (timing accurate to 10ppm)
4 Thermistor jacks
All extra pins broken out on both processors (allows using the 32u2 for LUFA AVR programmer, etc.)
2 channel SDRAMPS compatible SPI breakout
Motor Drivers

5 A4982 1/16th microstep motor drivers (A4984 1/8th prior to v1.1) (2 connectors on Z for Prusa Mendel and other dual Z printer designs)
Digital Trimpot for stepper current control
Current limit on driver IC VCC to prevent permanent latchup
Microstep mode configured by MCU through firmware (no jumpers needed)
Test points for driver control signals
Step and Direction pins are on their own ports for synchronous movement capability
Extra driver ports broke out for up to 3 additional drivers (some of the motor extension pins are shared with max endstop and a pin allocated for SPI-SS extensions)
PWM DC outputs (Extruders, Fans, Etc.)

6 outputs
Low resistance mosfets for cool running
Indicator led for each channel
Power

Three independent power rails for flexible input power configurations
Heated Bed, 15A 12-24V (version earlier than 1.1 limted to 14A 16V due to fuse rating, see rambo_development for hacks)
Extruders and fans, 5A 12-24V (fuse can be exchanged for up to 10A capacity) 10V-26V input voltage
Motors, 5A 12-24V (fuse can be exchanged for up to 10A capacity) 10V-26V input voltage
Built in SMPS for 5V generation

**working video**

https://youtu.be/pk3Up3YNx2M


### The rangoli drawing BOT

fig[3]



This simple looking cute little robot consists of various complex mechanisms to draw the rangoli,this bot takes images from the computer and executes the run-line code and the sends the encoded photo to the bot.The bot uses GPS technology for movement and proper alignment.The robot has a camera installed,which constantly clicks the photos and sends them to the computer,wherein these images are processed and the robot is guided.The bot uses servo moters and vibrators to pour the ragoli.


fig[4]


 ### The Rangoli   Robot 

fig[5]


This robot uses the MATLAB software to print the image.The image to be printed is given to the machine through MATLAB,which converts the colour image into a binary imag(the binary image consists of 1's and 0's)and is sent to the robot. After getting all the required data the robot starts drawing the image pixel by pixel.

## manual or direct solutions
***
 ### by free hand drawing

![fig[6]: free hand drawing](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQeBj7QuTqe0TmpA1DAMcxOp4UXfAX3f6-1QM0EQ9-V9-si_g6J)

It is a natural,oldest and most preffered method of drawing rangoli. but it requires lot of energy,human effort and time,though it is the most perfect of drawing rangoli.


### Rangoli pen (or) Rangoli cone

_![Fig[7]:Rangoli pen](http://www.rangoliworld.org/images/flour_regulator.jpg)_
The rongoli machine is a simple machine which uses the gravity for the outflow of the rangoli.The designs of the rangoli can be changed by changing the nozzle of the rangoli pen


### netted pattern rangoli drawing

![Fig[8]: netted pattern](http://www.rangoliworld.org/images/rangoli-instrument-collection.jpg)

This is another simple method of drawing rangoli. In this technique a netted instrument which has a pre-embossed design, in which when the rangoli powder is and added given small jerks the pre-embossed design is formed. 

## **Preface on the components used**
***
### DC motor

![Fig[9]: working of dc motor](https://www-magneticinnovations-com.exactdn.com/wp-content/uploads/2018/08/DC-motor-how-it-works.jpg?strip=all&lossy=1&w=699&ssl=1)

It is a type of brushed electromrotor, which consists of two parts a stator and a rotor. The rotor is covered by a permanent magnet(PMDC){which is placed in a appropriate positions} or electromagnetic windings(SWDC){where the rotor is wound across numerous windings}and they are located putside the motor.
The rotor or the armature is located inside.The rotor contains coil windings which when are supplied DC to them produce magnetic field. The rotataion is caused due to the fact that the rotor is attrscted by the opposite poles while the stator stays intact to the same position