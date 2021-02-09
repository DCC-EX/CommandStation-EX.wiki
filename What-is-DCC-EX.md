WORK IN PROGRESS

DCC-EX is the software that runs in the command station CPU and generates the electrical signals to the track to power and control your locos and accessories. It converts commands from an external source (JMRI or throttles) into the track signals.

There are 4 essential building blocks to this:

1. A command input system and parser. This accepts all the input commands such as ```<t 1 3 55 1>``` (which means drive loco 3 at speed 55 forwards)  and extracts the meaning and parameters from the text. It then calls the appropriate DCC function (e.g ```DCC::setThrottle(3,55,1);```

2. The DCC packet layer. This provides functions such as setThrottle() or writeCV() to represent the various DCC operations that can be sent to the track. Each functions builds a DCC message (normally 3 or 5 bytes) which are in the formats laid down in the DCC standard. In addition this layer conrtains the steps necessary to manage complex DCC interactions such as those required to read CVs from locos on the programming track. Packets are passed to the next layer (Waveform) for transmission to the track.        

3. The DCC Waveform layer is responsible for creating the precisely timed digital signal to represent the packets it is asked to transmit. Each bit transmitted involves 2 changes of polarity for the track power and this happens every 58uS or 116uS dependingh on whether a zero or 1 bit is being sent. In addition packets must be prefixed by a number of 1 bits preamble, and then each byte of the packet is prefixed by an extra zero bit. The requests to change the track polarity are made by calling the MotorDriver layer.

4. The Motor Drivare Layer