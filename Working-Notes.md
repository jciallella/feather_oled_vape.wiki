Need to assign colors to eeprom or something to pass along to fire command and also save on restart.
Setup reset/enable controller.


Battery Voltage Divider

"BAT" Pin --> 100K Resistor (LL) --> 100K Resistor (RL) / "A1" Pin / 100K Resistor (LL) --> 100K Resistor (RL) --> Ground


battery is 4.5Wh


Separate wire for pass-through?

Versions
Slim-Mod
Screen-Mod
Light-Mod



L Pin: Power From Arduino
M Pin: Power To 510
R Pin: Ground


When you send a HIGH signal to the gate (control pin), the transistor switches and allows current to flow from the source (in) to the drain (out).

So we connect it so that our motor, solenoid or light is connected to V+ but not ground (V-). Ground is connected to the transistor’s drain.


Peltier design. One side heats oven, other side cools airway


Back panel needs cutout for thin plastic / wood insert where the QI chip will sit -- can also be used as an aesthetic feature

Charging lights (on lipo charger) will need to face the back of the mod since teh breadboard covers the front
--> Temperature switch on same side there?  Maybe move to front panel, under fire buttons?

Needs Power Switch or timeout device... just a wait time after input done 3 seconds then turns off