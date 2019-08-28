# Gathering pertinent information



## sources
***
![](![fig[4]:X-Y plotter mechanism](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/3dModel.jpg))
 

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

https://youtu.be/pk3Up3YNx2M  [1*]

reference:http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/machine.html


### The rangoli drawing BOT

![](https://user-images.githubusercontent.com/46932559/52137787-6e961400-2671-11e9-9da8-437bafc0fb27.png)

This simple looking cute little robot consists of various complex mechanisms to draw the rangoli,this bot takes images from the computer and executes the run-line code and the sends the encoded photo to the bot.The bot uses GPS technology for movement and proper alignment.The robot has a camera installed,which constantly clicks the photos and sends them to the computer,wherein these images are processed and the robot is guided.The bot uses servo moters and vibrators to pour the ragoli.

reference:https://www.youtube.com/watch?v=W8Rcg6lYPcU


 ### The Rangoli   Robot 

![](https://user-images.githubusercontent.com/46932559/52138340-e0bb2880-2672-11e9-95ec-f040fe374c4b.png)


This robot uses the MATLAB software to print the image.The image to be printed is given to the machine through MATLAB,which converts the colour image into a binary imag(the binary image consists of 1's and 0's)and is sent to the robot. After getting all the required data the robot starts drawing the image pixel by pixel.

reference:https://www.youtube.com/watch?v=urSn8x7NfRU

## **CNC mechanism**
***
![Fig[10]: X-Y plotter mechanism](https://www.stemfinity.com/image/cache/catalog/Makeblock/Makeblock-XY-PlotterRobotKitv2.0-withElectronics-2-500x554.jpg)

Numerical control (NC) is the automation of machine tools that are operated by abstractly programmed commands encoded on a storage medium, as opposed to control manually via hand wheels or levers, or mechanically automated via cams alone. In modern CNC systems, end-to-end component design is highly automated using computer-aided design (CAD) and computer-aided manufacturing (CAM) programs. The programs produce a computer file that is interpreted to extract the commands needed to operate a particular machine via a postprocessor, and then loaded into the CNC machines for production.NC, and later CNC, allowed for tremendous increases in productivity for machine tools because the machines could be run automatically without requiring constant attention from their operator. The history of numerical control began when the automation of machine tools first incorporated concepts of abstractly programmable logic, and it continues today with the ongoing evolution of computer numerical control (CNC) technology. The first NC machines were built in the 1940s and 1950s, based on existing tools that were modified with motors that moved the controls to follow points fed into the system on punched tape. These early servomechanisms were rapidly augmented with analog and digital computers, creating the modern computer numerical control (CNC) machine tools that have revolutionized the machining processes. Other methods of transferring CNC programs to machine tools, such as diskettes or direct connection of a portable computer, are also used. Punched tapes are more robust. Floppy disks, USB flash drives and local area networking have replaced the tapes to some degree, especially in larger environments that are highly integrated. The proliferation of CNC led to the need for new CNC standards that were not encumbered by licensing or particular design concepts, like APT. A number of different "standards" proliferated for a time, often based around vector graphics mark up languages supported by plotters. One such standard has since become very the "G-code" that was originally used on Gerber Scientific plotters and then adapted for CNC use. The file format became so widely used that it has been embodied in an EIA standard. In turn, while G-code is the predominant language used by CNC machines today, there is a push to supplant it with STEP-NC, a system that was deliberately designed for CNC, rather than grown from an existing plotter standard. While G-code is the most common method of programming, some machine-tool/control manufacturers also have invented their own proprietary "conversational" methods of programming, trying to make it easier to program simple parts and make set-up and modifications at the machine easier (such as Mazak's Mazatrol, Okuma's IGF, and Hurco).These have met with varying success. A more recent advancement in CNC interpreters is support of logical commands, known as parametric programming (also known as macro programming)

### Mechanical review systems
***
materials for a given job. The choice of materials has a direct impact on performance, precision, repeatability, longevity, and mechanical noise transfer into the parts. The mechanical subsystem is The mechanical subsystem of a CNC provides the means needed to cut and machine various comprised of the guide system, the drive system, and the frame housing structure. Each of these systems has a direct impact on the aforementioned qualities of a CNC. The remainder of this section will focus on the types of these systems and look at the advantages and disadvantages of each.

![](https://user-images.githubusercontent.com/46932559/52136943-52917300-266f-11e9-8ee5-d27b6703391b.png)

### Drive designs
***

The purpose of the drive mechanics is to transfer the torque provided by the electric drive motors into linear motion to move the tool head. Since CNC machines require linear movement in multiple axes, multiple screw systems are most often used to accomplish this goal. These systems offer a simple and compact means of transmitting power and motion with excellent reliability. For these machines, the screws are turned by motors, generating linear motion and thrust in the nut. There are two main types of screws and both power screws and ball screws operate in this way. However, the differences arise in the efficiency with which this motion is transmitted, the friction loss, the allowable rotational speed, and the required linear speeds.

### Communications
***
In order for the CNC to process any design implanted into it, the machine must have a connection system between itself and the software being used by the computer. Many connections used today are very common to people from using cable linking to add pictures to their computer hard drive or using a modem connection to log on to the internet. We will discuss the four major types of communication systems between computers and other hardware including

• USB Ports
 • Serial Ports
 • Parallel Ports 
• Ethernet

### Software
***
Low cost, home and small business CNCs require at least one software package to operate. This is the basic package which allows the user to open a graphics file and command the system to machine the part. There are several basic interface software
• Mach 3 
• EMC (Enhanced Machine Controller) 
• BOB CAD CNC
 • Desk CNC

### Electrical
***

1.7 inch (43.2 x 43.2 mm) faceplate. The NEMA 17 is larger and higher torque. NEMA 17 size, with approximately the following specifications, can also work: 1.5A to 1.8A current per phase 1-4 volts 3 to 8 mH inductance per phase 44 N·cm (62oz·in, 4.5kg·cm) or more holding torque 1.8 or 0.9 degrees per step (200/400 steps/rev respectively) 200-steps-per-revolution, NEMA 17 (1.7 in square foot print, 5mm shaft diameter), 12V motor. The Mosaic stepper is typical of common high resolution motors – a full revolution requires 200 steps, while each step turns the shaft only 1.8° for a full step, or 0.9° in half-stepping mode. This sized motor is commonly used in household appliances, medical equipment, stage lighting devices, and in various industrial control applications.[6] Motor Driver for XY-Plotter In this project, Single Axis TB6600 Stepper Motor Driver IC is used to control the stepper motors. The pin description of stepper motor driver is shown in  the Table

![Fig[11]](https://user-images.githubusercontent.com/46932559/52137162-f713b500-266f-11e9-807a-399dbd6082be.png)

### Software Installation
 Mach3 is distributed by ArtSoft USA over the Internet. When run the downloaded file, will be guided through the usual installation steps for a Windows program such as accepting the license conditions and selecting the folder for Mach3.ArtSoft USA recommends that allow Mach3 to use its default installation folder C:\Mach3. Need the parallel port driver to interface with the machine tool. Because Mach3 interface to the motor drivers, limit switches, and other hardware through the PC’s parallel port(s).

### Hardware implementation of X-Y plotter mechanism
***
![fig[11]](https://user-images.githubusercontent.com/46932559/52137495-afd9f400-2670-11e9-9495-d8d07005d4de.png)


XY-Plotter is a mini Computer Numerical Control (CNC) machine. XY-Plotter is a drawing robot based on make block platform, precision is 0.005mm, working area is 310mm × 390mm.In this project, specifications of a simple prototype XY- Plotter is achieved by drawing the figure, by writing the desired text with a theoretical resolution 0.005mm and maximum feed rate 50mm/minutes. If we want to use the XY- Plotter, we first open the Croal Draw Software. Next, we write desired text or plot the figure which we want to design and then save as dxf.file. Second, we open the Lazy CAM Software and .dxf file from Coral Draw is inserted to Lazy CAM Software to produce G Code. XY- Plotter is actually run with Mach3 Software using the G Code. We already use the .dxf and .dwf file type that changing G Code. Finally, the desired output is achieved and we can see it on the drawing paper.

Abriged from the journal of,
Author: Mya Thandar Kyu & War War Htun
Article Title:International Journal of Science, Engineering and Technology Research (IJSETR)
Source title:science
Volume and issue:  Volume 7, Issue 7
publication date: july,2018
page no: 507-511

reference:  http://ijsetr.org/wp-content/uploads/2018/07/IJSETR-VOL-7-ISSUE-7-507-511.pdf 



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
***
![Fig[14]:working of dc motor](https://s.hswstatic.com/gif/motor.gif)


It is a type of brushed electromrotor, which consists of two parts a stator and a rotor. The rotor is covered by a permanent magnet(PMDC){which is placed in a appropriate positions} or electromagnetic windings(SWDC){where the rotor is wound across numerous windings}and they are located putside the motor.
The rotor or the armature is located inside.The rotor contains coil windings which when are supplied DC to them produce magnetic field. The rotataion is caused due to the fact that the rotor is attrscted by the opposite poles while the stator stays intact to the same position

### Servo motor
***

The servo motor is most commonly used for high technology devices in the industrial application like automation technology. It is a self contained electrical device, that rotate parts of a machine with high efficiency and great precision. The output shaft of this motor can be moved to a particular angle. Servo motors are mainly used in home electronics, toys, cars, airplanes, etc.This article discusses about what is a servo motor, servo motor working, servo motor types and its applications.

![](https://www.rchelicopterfun.com/images/xFutaba-Brushless-Servo-300pics.jpg.pagespeed.ic.AggH9x9Hv1.jpg)


A unique design for servo motors are proposed in controlling the robotics and for control applications. They are basically used to adjust the speed control at high torques and accurate positioning. Parts required are motor position sensor and a highly developed controller. These motors can be categorized according the servo motor controlled by servomechanism. If DC motor is controlled using this mechanism, then it is named as a DC servo motor. Servo motors are available in power ratings from fraction of a watt to 100 watts.The rotor of a servo motor is designed longer in length and smaller in diameter so that it has low inertia.

### stepper motor
***

Stepper motor is a specially designed DC motor that can be driven by giving excitation pulses to the phase windings. They cannot be driven by just connecting the positive and negative leads of the power supply.

They are driven by a stepping sequence which is generated by a controller.

![](https://www.orientalmotor.com/images/stepper-motors/stepper-motor-structural-diagram.jpg)

Working of Permanent Magnet Stepper Motor. The operation of this motor works on the principle that unlike poles attract each other and like poles repel each other. When the stator windings are excited with a DC supply, it produces magnetic flux and establishes the North and South poles.

### Arduino mega
***

![](https://cdn.instructables.com/FSP/5X55/GE7L4I4O/FSP5X55GE7L4I4O.LARGE.jpg?auto=webp&crop=3:2)


The Arduino Mega 2560 is a microcontroller board based on the ATmega2560 (datasheet). It has 54 digital input/output
pins (of which 14 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal
oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support
the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to
get started. The Mega is compatible with most shields designed for the Arduino Duemilanove or Diecimila.


### IR sensor
***
IR (infrared) sensors detect infrared light. The IR light is transformed into an electric current, and this is detected by a voltage or amperage detector.A property of light-emitting diodes (LEDs) is that they produce a certain wavelength of light when an electric current is applied--but they also produce a current when they are subjected to the same wavelength light.

![](https://electricalfundablog.com/wp-content/uploads/2018/09/How-Infrared-Sensor-Works_thumb.png)

Infrared is light that has a wavelength longer than visible red light. The ranges of infrared include near infrared, mid infrared and far infrared, spanning wavelengths from about 710 nanometers (near infrared) to 100 micrometers (far infrared).

### Breadboard
***
A breadboard is a simple device designed to let you create circuits without the need for soldering. They come in various sizes, and the design can vary

![](https://www.engineersgarage.com/sites/default/files/wysiwyg_imageupload/1/Breadboard-1_0.jpg)

 Basically, a bread board is an array of conductive metal clips encased in a box made of white ABS plastic, where each clip is insulated with another clips. There are a number of holes on the plastic box, arranged in a particular fashion. A typical bread board layout consists of two types of region also called strips. Bus strips and socket strips. Bus strips are usually used to provide power supply to the circuit. It consists of two columns, one for power voltage and other for ground.
Socket strips are used to hold most of the components in a circuit. Generally it consists of two sections each with 5 rows and 64 columns. Every column is electrically connected from inside.

### 2 channel relay
***
![](https://core-electronics.com.au/media/catalog/product/cache/1/image/650x650/fe1bcd18654db18f328c2faaaf3c690a/d/e/device17_1000.jpg)

The relay module is an electrically operated switch that allows you to turn on or
off a circuit using voltage and/or current much higher than a microcontroller could
handle. There is no connection between the low voltage circuit operated by the
microcontroller and the high power circuit. The relay protects each circuit from each
other.
The each channel in the module has three connections named NC, COM, and
NO. Depending on the input signal trigger mode, the jumper cap can be placed at high 
level effective mode which ‘closes’ the normally open (NO) switch at high level input and
at low level effective mode which operates the same but at low level input.


## Cost estimation
The cost estimation to the existing solution is 4500-5000 INR

### **Bibilography**
***
fig[1]:http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/mainFrame.jpg

fig[2]:http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/roller.jpg

fig[3]:http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/crossOver.png

fig[4]:http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/3dModel.jpg

fig[5]:http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/Rambo-conn-all.jpg

fig[6]:https://user-images.githubusercontent.com/46932559/52137787-6e961400-2671-11e9-9da8-437bafc0fb27.png

fig[7]:https://user-images.githubusercontent.com/46932559/52138340-e0bb2880-2672-11e9-95ec-f040fe374c4b.png

fig[8]:https://www.stemfinity.com/image/cache/catalog/Makeblock/Makeblock-XY-PlotterRobotKitv2.0-withElectronics-2-500x554.jpg

fig[9]:https://user-images.githubusercontent.com/46932559/52136943-52917300-266f-11e9-8ee5-d27b6703391b.png

fig[10]:https://user-images.githubusercontent.com/46932559/52137162-f713b500-266f-11e9-807a-399dbd6082be.png

fig[11]:https://user-images.githubusercontent.com/46932559/52137495-afd9f400-2670-11e9-9495-d8d07005d4de.png

fig[12]:https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQeBj7QuTqe0TmpA1DAMcxOp4UXfAX3f6-1QM0EQ9-V9-si_g6J

fig[13]:http://www.rangoliworld.org/images/flour_regulator.jpg

fig[14]:http://www.rangoliworld.org/images/rangoli-instrument-collection.jpg

fig[15]:https://s.hswstatic.com/gif/motor.gif

fig[16]:https://www.rchelicopterfun.com/images/xFutaba-Brushless-Servo-300pics.jpg.pagespeed.ic.AggH9x9Hv1.jpg

fig[17]:https://www.orientalmotor.com/images/stepper-motors/stepper-motor-structural-diagram.jpg

fig[18]:https://cdn.instructables.com/FSP/5X55/GE7L4I4O/FSP5X55GE7L4I4O.LARGE.jpg?auto=webp&crop=3:2

fig[19]:https://electricalfundablog.com/wp-content/uploads/2018/09/How-Infrared-Sensor-Works_thumb.png

fig[20]:https://www.engineersgarage.com/sites/default/files/wysiwyg_imageupload/1/Breadboard-1_0.jpg

fig[21]:https://core-electronics.com.au/media/catalog/product/cache/1/image/650x650/fe1bcd18654db18f328c2faaaf3c690a/d/e/device17_1000.jpg

**references(DIY's)**

The Rangavalli:Nozel of rangoli drawing machine Retrived 
from, http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/machine.html

The Rangoli drawing BOT:https://www.youtube.com/watch?v=W8Rcg6lYPcU

The Ragoli Robot:https://www.youtube.com/watch?v=urSn8x7NfRU

**Journals**

 Mya Thandar Kyu & War War Htun, International Journal of Science, Engineering and Technology Research (IJSETR), Volume 7, Issue 7, july,2018, 507-511


