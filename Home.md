# Overview
FortiusANT enables a usb-connected Tacx trainer to communicate with TrainerRoad or Zwift through ANT.

FortiusANT is running on the computer where the trainer is connected and broadcasts the ANT+ signal, using a dongle, to another computer or tablet. You might also run TrainerRoad or Zwift on the same computer and then two ANT+ dongles on the same computer are required.

Fortius ANT is a python-program, developed on Windows 7-64, for Tacx Fortius.
Of course it may run on other environments, feed-back is highly appreciated.

# Thanks
FortiusANT is based upon the methods and architecture from [Antifier](https://github.com/john-38787364/antifier)
and uses the interface description from [TotalReverse](https://github.com/totalreverse/ttyT1941)
and without their work, FortiusANT would not have existed. Same is valid for [Golden Cheetah](https://github.com/GoldenCheetah/GoldenCheetah/) for i-Magic's resistance formula's and the i-Vortex software interface.

Thanks to [darkpotpot](https://github.com/darkpotpot) and [iepuzaur](https://github.com/iepuzaur)
for testing the i-Vortex, [yegorvin](https://github.com/yegorvin) for testing the iMagic power curve and [ElDonad](https://github.com/ElDonad) for cracking the CYCPLUS dongle issue. Last but not least [mattipee](https://github.com/mattipee) for enthusiasm on programming, correctness and testing as well as valuable github- and vsc-lessons. Of course thanks to all who have reacted and added to FortiusANT improvements.

FortiusANT has been improved in 2020's corona era, locked-down@home - sporting@home - programming@home. It shows where github code-sharing and joint effort can bring us; a new and inspiring experience for myself.

# Description
A CTP (Cycling Training Program) send commands to the FE-C (Controllable Fitness Equipment) through ANT.
There are two modes: Power- or Ergo-mode and Resistance- or Slope-mode.

## Resistance
It is important to understand that an FE-C only knows 'resistance' which is the torque to turn the braking axle.
From physics we know that **power (Watt) = torque (Nm) * speed (km/hr)**.
For a given resistance, the power required is lineair with the speed (=cadence), provided you do not change gears.
Also, for a given resistance and cadence, the power required is lineair with the gear-ratio.

PS. This is especially valid for the older trainers; Tacx i-Vortex can be set natively to a defined Power.

## Power- or Ergo-mode
In Powermode the CTP sends the required power to the FE-C and regardless gear or cadence, the requested power is constant.
FortiusANT calculates the **resistance = power/speed** (with some constants applied).
Note that, if you change gears and/or cadence, the required power will remain equal because the resistance is adjusted.

## Resistance mode
In resistance mode, FortiusANT receives the required grade from CTP. Grade may vary from -20% (downhill) to +20% (uphill).
FortiusANT must calculate the resistance to be sent to the FE.

The power required to ride up a hill is based upon the given grade with a weight of 90 kg (rider + bike) at a given speed'. Input parameters are grade (from CTP), weight and speed (as measured by FE).
Result is Power and conversion to resistance is described above.

## Abbreviations
CTP = Cycling Training Program, examples are [Trainer Road](https://www.trainerroad.com/), [Zwift](https://zwift.com/), [Rouvy](https://rouvy.com).

FE = Fitness Equipment, your Tacx Trainer

FE-C = Controllable Fitness Equipment; all Tacx Trainers we deal with are controllable by a CTP



# Command line
USAGE: FortiusAnt.py [-a] [-d DEBUG] [-g] [-h] [-H HRM] [-m] [-M] [-n] [-p FACTOR] [P] [-s]

Program to broadcast data from USB Tacx Fortius trainer, and to receive resistance data for the trainer

## optional arguments:
Basic

    -h,                   Show this help message and exit
    -a,                   Automatically start
    -g,                   Run with graphical user interface

Advanced

    -H HRM,               Use this Heart Rate Monitor (0: default, -1: none, undefined: use Tacx Fortius)
    -m,                   Run manual power (ignore target from antDongle)
    -M,                   Run manual grade (ignore target from antDongle)
    -n,                   Do not calibrate before start
    -p FACTOR,            Adjust target Power by multiplying by this factor for static calibration
    -P,                   Power mode has preference over Resistance mode (for 30 seconds)

Developer

    -d DEBUG,             Show debugging data
    -s,                   Simulated trainer to test ANT+ connectivity

## Examples:
    FortiusAnt.py           FortiusANT is started without user-interface, -a is assumed
    FortiusAnt.py -g -a     FortiusANT is started with user-interface and starts automatically
    FortiusAnt.py -g -m     FortiusANT is started with user-interface
                            No CTP is required, power can be set using the console
                            Although intended for interface testing, you could do a manual
                            ride this way
    FortiusAnt.py -g -s     FortiusANT is started with user-interface
                            No FE is required, automatic response to CTP is generated
                            This is intended for interface testing

## Values
    DEBUG               Is a binary flag list what to write to the logfile,
                            0=nothing, 127=everything
                        No              = 0
                        Application     = 1
                        Function        = 2
                        antDongle       = 4
                        usbTrainer      = 8
    FACTOR              Correction factor 0.9 ... 1.10
    HRM                 The device ID of the Heart Rate Monitor to be used (0: pair with first found)

# User interface
After starting FortiusANT, you will see a user-interface with four buttons:
- Locate HW
- Runoff
- Start
- Stop

## Locate HW
Checks for the presence of USB-trainer and ANT-dongle.
If succesfull, results are displayed and the button is disabled.

## Rundown test
To ensure comparable training sessions, the trainer should provide the same relative resistance each time
1. Aim for about 100psi in tyre when cold
2. Warm up for 2-3 minutes to warm rubberer
3. Perform test- try for about a 7 second rundown from 40kph

## Start
Pressing this button starts FortiusANT to listen to the USB-trainer and ANT-dongle and exchange info between them.

FortiusANT starts to calibrate the trainer (unless -n is specified).
Calibration means that the brake rotates the wheel at 20 km/hr and returns the resistance found.
As soon as the resistance is constant, the calibration stops.
The calibration time is at least 30 seconds (warming up the tyre) and stops when the resistance value is constant.

Note that the Fortius starts calibration when you turn the pedal as if starting to cycle, that is the manual action to take.

After calibration, the Fortius is ready for training.

## Stop
Pressing this button stops the currently running process (runoff, calibration or operational mode).

## Buttons on the Fortius console
There are four buttons: Cancel, Enter, Up, Down.

Cancel is active in all modes.

If not in an active mode, Up/Down navigate through the menu, Enter activates the selected button and cancel exits FortiusANT.

In manual mode or normal resistance mode, Up/Down increase/decrease the resistance of the Fortius.

![image](https://user-images.githubusercontent.com/47486941/79310608-8b2c0e00-7efc-11ea-816b-813202948105.png)

# Requirements
- Windows ([XP](https://github.com/WouterJD/FortiusANT/issues/60#issuecomment-618970728) and higher), Linux PC, Macintosh with python 3
- Windows without python, using the executable version.
- ANT+ dongle to broadcast data - standard Garmin and Suunto dongles tested. Any dongle with hardware ID 0fcf:1004, 0fcf:1008 or 0fcf:1009 should work
- if Rouvy, Trainer Road, Zwift, etc is used on the same system, a second ANT+ dongle is required
- Tacx trainer. USB-trainers with 1902, 1904, 1932 and 1942 head unit and ANT+ i-Vortex are supported.

# Installation
## FortiusANT
Download the python code or executable for the application from:
https://github.com/WouterJD/FortiusANT

## Python version
Python is NOT required when you use the Windows executable.

Otherwise, Python version 3 is required. If you have multiple instances of python installed, mind the PATH settings!

The python version can be checked with the following commands:
>     python --version
>     pip --version
You can check whether the most recent pip is installed with the command:
>     pip install --upgrade pip

As soon as python is installed correctly, the modules that are required for FortiusANT can be installed as follows:
>     pip install -r requirements.txt
the requirements file is available in [code/pythoncode](https://github.com/WouterJD/FortiusANT/blob/master/pythoncode/requirements.txt)

## MacOS:
** to be supplied, since I have no MacOS environment to test

Hints:
libusb can be installed using `brew install libusb`; Get brew if you don't have it already: https://brew.sh/.

## Linux: (Root required)
** to be supplied, since I have no linux environment to test

Refer to [AntBridge](https://github.com/pepelkod/AntBridge)' installation instructions for hints.

## Windows:
You will need to reinstall your trainer as a libusb-win32 device.

Download software from https://sourceforge.net/projects/libusb-win32/
- Read the [wiki](https://sourceforge.net/p/libusb-win32/wiki/Home/), sections **download** and **Device Driver 
Installation**
- Download libusb-win32-bin-1.2.6.0.zip from [files/libusb-win32-releases/1.2.6.0/](https://sourceforge.net/projects/libusb-win32/files/libusb-win32-releases/1.2.6.0/)
- Unzip the file

Uninstall

### **Note however: If your TTS4 software is already installed and registered then that should work. If it isn't, it won't as the registration servers have been switched off. The only software that works without registration is Fortius v2.02.**
### **Never uninstall TTS4 if you have a working registered copy as there is no way to reinstall it and re-register it.**
### **(Thanks to Shaun Murray, @aegisdesign, sept 2020).**

- Open device manager, right click on the device and click "Uninstall". It may be listed as a "Jungo" device 
(see http://www.tacxdata.com/files/support/Windows10driverissues.pdf - DO NOT RUN TacxDriversSetup.exe!)
- Unplug the trainer, wait 5 seconds, and plug it back in again

Install option 1
- Find it again (usually under other devices>VR-interface)
- Right click and select "update driver software"
- Select "Browse my computer for driver software"
- Select "Let me select from a list of device drivers on my computer"
- Select libusb-win32 devices
- Select ANT USB Stick 2, then OK in the warning, then close
Your USB-trainer is now installed as "ANT USB Stick 2" which works, but perhaps is not a very clear name.

Install option 2
- Go to the ..\libusb-win32-bin-1.2.6.0\bin folder
- Start inf-wizard.exe, click next
- Select "VR-Interface" (which is the USB-device you plugged in again), click next
- Specify the name for Manufacturer (Tacx) and Device (VR-Interface), click next
- Store the results in the same folder; this creates a file like VR-Interface.inf
- Complete the installation
- Now the USB-trainer is installed as "VR-Interface" (you could have chosen for "Fortius Virtual Trainer")
- Technically, it is the same as option 1, but especially if you have two ANT sticks and one Tacx Trainer a named device is nicer. The names will only show up in device manager and ExplorANT and have little significance for the end-user.