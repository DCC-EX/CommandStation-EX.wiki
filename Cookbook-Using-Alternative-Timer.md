By default the CommandStation code uses Arduino Timer1. This may be very inconvenient if you are trying to also use a library that depends on Timer1.

It is possible to override the choice of timer to use Timer2 or Timer3 (assuming your CPU has them) by adding a parameter to the DCC::begin function call in your CommandStation-EX.ino as follows

```
   DCC::begin(STANDARD_MOTOR_SHIELD,2);
 or 
   DCC::begin(STANDARD_MOTOR_SHIELD,3);

```
You may, of course, be using a different STANDARD_MOTOR_SHIELD in the above. 
