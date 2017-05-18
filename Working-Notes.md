Piezo --> Needs to be connected to pin #2 for interrupt (wake).  Starting with pin A0, but maybe attach the two? 
Second wire to piezeo from another pin (output) if ground isn't shorted to make sound?

Instead of 3rd menu being on screen press, it could emerge if C is pressed

When screen off and fire button used, errors occur. Check into this.

Need to translate eeprom byte into the correct fire color & start there on second menu as well. Got color now I need to figure out addresses


Separate wire for pass-through?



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