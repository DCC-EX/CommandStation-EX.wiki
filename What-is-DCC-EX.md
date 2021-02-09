WORK IN PROGRESS

DCC-EX is the software that runs in the command station CPU and generates the electrical signals to the track to power and control your locos and accessories. It converts commands from an external source (JMRI or throttles) into the track signals.

There are 4 essential building blocks to this, each designed to do a job well without worrying about the other layer issues :

1. A command input system and parser. (see code file DCCEXParser.cpp) le DCCEXParser.cpp)  This accepts all the input commands such as ```<t 1 3 55 1>``` (which means drive loco 3 at speed 55 forwards)  and extracts the meaning and parameters from the text. It then calls the appropriate DCC function (e.g ```DCC::setThrottle(3,55,1);```

2. The DCC packet layer. (see code file DCC.cpp)  This provides functions such as setThrottle() or writeCV() to represent the various DCC operations that can be sent to the track. Each functions builds a DCC message (normally 3 or 5 bytes) which are in the formats laid down in the DCC standard. In addition this layer conrtains the steps necessary to manage complex DCC interactions such as those required to read CVs from locos on the programming track. Packets are passed to the next layer (Waveform) for transmission to the track.        

3. The DCC Waveform layer (see code file DCCWaveform.cpp) is responsible for creating the precisely timed digital signal to represent the packets it is asked to transmit. Each bit transmitted involves 2 changes of polarity for the track power and this happens every 58uS or 116uS depending on whether a zero or 1 bit is being sent. In addition packets must be prefixed by a number of 1 bits preamble, and then each byte of the packet is prefixed by an extra zero bit.This layer operates on a continuous 58uS interrupt cycle and manages both the main and programming track signals simultaneously. If there are no packets to send then this sends IDLE packets to the main track or RESET packets to the program track.  The requests to change the track polarity are made by calling the MotorDriver layer. 

4. The Motor Driver Layer (see code file MotorDriver.cpp) is responsible for communicating with the motor shield hardware in order to control the power and polarity of each track and checking the current for overloads. Each of the two tracks (main and programming) has a MotorDriver instance associated with it and each is configured with the Arduino pin numbers appropriate for the hardware you are using and the various factors necessary for converting current readings into milliamps. In this way, all the remainder of the command station is insulated from the need to understand the hardware configuration and it is possible to use different hardware combinations rather than just the standard shields.

In essence, the remainder of the code is for ancillary purposes (such as string formatting) or for optional features such as Wifi/Ethernet support, WitThrottle support, LCD/OLED displays and Turnouts/Outputs/Sensors but is not fundamental to the basic concept.
  
    