By default, the Command station starts up with the PROG and MAIN power switched off.
In general the PROG power can be ignored because it will auto power-on if a programming command is sent.

You can change the start-up power setting by adding the following line of code to an optional file named mySetup.h which can be used for any commands you wish to issue as the command station starts.

```
  SETUP("<1>");
```
  