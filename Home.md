# Welcome to the HandiRace wiki!

The HandiRace Project is a mobile application and an arduino-based hardware that provide a game oriented wheelchair racing simulator. It can be used by paralympic athletes during their indoor training, as well as during their demonstration to the general public.

# Things used in this project
## Hardware Components

* [Arduino Mini 05](https://store.arduino.cc/usa/arduino-mini-05)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/ArduinoMini.jpg)

* [HC-05 Bluettoth ModuleHC-05 Bluettoth Module](https://www.amazon.com/HiLetgo-Wireless-Bluetooth-Transceiver-Arduino/dp/B071YJG8DR)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/HC-05Bluetoothmodule.jpg)

* [LED DEL](https://www.newark.com/multicomp-pro/mcl053md/led-red-t-1-3-4-5mm-15mcd-625nm/dp/14N9416?COM=ref_hackster)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/LED.jpg)

* [Resistor 220 ohm 220 Ohm Resistor](https://www.amazon.com/Projects-25EP512220R-220-Resistors-Pack/dp/B0185FJ6RY?ref_=fsclp_pl_dp_7)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/220ohm.jpg)

* [Resistor 220 ohm 18 Ohm Resistor](https://www.amazon.com/Projects-Resistors-Watt-Choose-Quantity/dp/B0777T7R4Y)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/18ohm.jpg)

* Resistance 220 ohm103 ceramic Capacitor

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/103Capacitor.jpg)

* [Serial Adapter Module for Arduino Serial Adapter Module for Arduino](https://www.amazon.com/Qunqi-FT232RL-Serial-Adapter-Arduino/dp/B014Y1IMNM)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/SerialAdapter.jpg)

## Hand tools and fabrication machines

* Soldering iron Soldering iron

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/soldering.jpg)

* 3d printing machine Ultimaker 2+

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/ultimaker2p.jpg)

# Story

## The Game
The game used in the HandiRace application is an 8-bit / racing style game. The benchmark for implementation is the OutRun game. This game was released in 1986, mainly developed for use on an arcade machine.

## Use
As explained in introduction, the aim of this project is to develop a plateform that can be used paralympic athletes during their indoor training, as well as during their demonstration to the general public. This kind of "hometrainer" allows the wheelchair to be used on site (same principle as a home trainer for bikes). Two wheelchairs are therefore installed on trainers side by side. Once the application and the game have started, the wheel rotation of the chair is captured, and used as input for our application. So we control the game car using the wheelchair.

The Hardware comes down to a box that allows two analog connections, to connect the two rotation detectors.

# Quick use
## Software
Download all the packages for use here: https://github.com/flouvat/HandiRace/tree/master/Documentation/download/software.zip
 


## 3D Printing plan
Download the 3D printing plan: https://github.com/flouvat/HandiRace/tree/master/Documentation/download/HandiRace_Module_v8.stl

# Schematics

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/Schem.PNG)

The assembly consists of an Arduino MINI card, with a Bluetooth card which allows remote communication between the Hardware module and the phone, a 9V battery and two assemblies for the sensors. (on the diagram, one of the sensors is not connected so as not to make it more complex than necessary).

# Materials
* Arduino Mini 05
* USB adapter
* Bluetooth card
* Resistor
* Capacitor
* DEL
* magnetic Sensor
* Battery 9V

# Software Set Up
## Arduino
For setting up the Arduino environment, it's more than simple. Just download the IDE available on the official Arduino website. No further manipulation is necessary. ([Arduino link](https://www.arduino.cc/en/Guide/HomePage))

## Apache Cordova
### Node.js
For the installation of the Apache Cordova Framework, we must start with the installation of Node.js. Installation is very simple, just go to this site: Node.js

### Apache Cordova
Once the installation of Node.js is done, you can install Apache Cordova by command line:

`npm install -g cordova`

Once installed, to create the project directory, you must manually create the directory in the desired location. Then, in the terminal, move to the project directory, and do the following command:

`cordova create [folder name] [reverse domain] [project name]`

### SDK / JDK
If you want to compile the files into a native Android file, you must install the various SDKs. Since I am making my project for an Android application, I will hang the Android SDK. But if the project is to be developed for IOS you need the IOS SDK, but to be able to develop an IOS application you must have a machine that works with the MAC OS operating system.

#### JDK
For the JDK it can be found on this site: [Java JDK](https://www.oracle.com/java/technologies/javase-jdk8-downloads.html). Then add the directory location to the PATH for easier accessibility and building.

#### Android SDK
I did not find the Android SDK on the official site. It no longer offers the SDK separately, they force a package with the Android Studio IDE. So I took the SDK on an alternative site, we can find it here: [Android SDK](https://www.techspot.com/downloads/5425-android-sdk.html). As for the JDK, we will add the Android SDK directory to the PATH for the same reason. Add the path to "Platform-tools" and "tools".

### Apache Ant
Apache Ant is not an SDK, but a command library. This library will facilitate the compilation of Apache Cordova project. You can find it here: [Apache Ant](http://ant.apache.org/bindownload.cgi). For Ant, once the Zip file has been decompressed, the bin file must be added to the PATH.

We can now add the SDK to the project with the following command (terminal)(you must be in the project directory):

`cordova platforms add android`

To build the file just type this command (terminal)(you must be in the project directory):

`cordova build`

### Error management
In a first step we can verify that all our tools are well implemented in the PATH, by calling them in the command prompt. At the command prompt, verify that each of these commands works:

`cordova`

`javac`

`node`

#### how to tell if a tool is installed incorrectly
If the Terminal gives you such answer :

`[command] is not recognized as an internal command or external, an executable program or a batch file.`

It means the tool is incorectly installed or linked to the PATH.

The last prerequisite is to place yourself in the cordova project file, and try the command :

`cordova requirements`

If something is missing, it will be indicated, and an installation method will be suggested.

## Wiring
This assembly is composed of four main modules

* DEL module
* switch module
* Bluetooth module
* Battery module


### DEL module
The DEL module is simple. On the positive leg of the DEL, it is necessary to add in series a resistance of 220 Ohms. Once the assembly is done, we connect the module to the Arduino board. The positive leg must be connected to PIN 9 of the Arduino board (following the code) and the second leg must be connected to the ground

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/DELModule.PNG)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/DELAssembly.jpg)

Here, I put the assembly in a sheath to avoid short circuit. And, for the sake of size, cables were taken from the PIN 5V and GND of the Arduino board

### Sensor module
For the sensor assembly, pay close attention to the diagram. the two cables pass through a capacitor in parallel. One is divided into two, connected to PIN 2 on the arduino board, and the other will go through a series resistor which will be connected to GND. The second cable is connected to the PIN 5V.
 
![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/cpateur.PNG)

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/SensorModule.jpg)

The module have been put in a sheath to avoid short circuits once again. Indeed, I have my modules as "sandwiches" to save as much space as possible.

### Bluetooth module
The bluetooth module only needs to be connected to the Arduino board. The VCC and GND PINs are connected by cables pulled from the Arduino board. The PIN RXD of the Bluetooth card must be linked to the PIN TX and the PIN TDX to the PIN RX.

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/BluetoothAssembly.jpg)

The blue cables are used here to indicate that they are the communication cables.

### Battery wiring
The battery wires get through a small whole in the module wall. The ground wire is directly connected to the Arduino ground. The VIN wire get trough a switch, and then, is wired to the 9V Arduino PIN.

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/battery_wiring.jpg)

### Sensor wiring
The sensor use the sensor module previously made. The positive wire is soldered to a connector, and the same for the ground one.

![](https://github.com/flouvat/HandiRace/blob/master/Documentation/img/sensor_wiring.jpg)
