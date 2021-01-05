# Wiring
It is worth noting here that it is not needed to have all the components listed here if you do not plan on using them, but it is recommended if you wish to play games which require these inputs (Half-Life Alyx, for example).

## Potentiometers
A slide potentiometer can be wired like so:
[[https://github.com/danwillm/Fngrs/docs/wiring_firmware/potentiometer.PNG]]
Many slide potentiometers have 4 pins on one end, and 2 on the other. This is so you can have two separate rails of different voltages, for one potentiometer. However, for this project, we only need to use one rail

As shown in the picture, make sure to use one "side" of the potentiometer, ie. the 2 right pins of the 4 pins on the side, and the right pin of the 2 pins on the other side.

Crimp the other end of the wire with a male jumper wire to plug it into the breadboard.

Attach the +ve to your 3.3v rail on the breadboard, gnd to any ground pin, and signal wires through `A0`-`A3`. Wire the potentiometers, A0 through A3 for the fingers as to go from left -> right.

You'll know if you've got the fingers the wrong way round as they will show up in the wrong order. Not an issue, simply reverse the order.
## Joysticks
Joysticks require have 4/5 outputs. If you have a joystick that has a button on it (most do), then you'll have 5 outputs. You can use this button with this project.

**For wiring the button**, refer to the buttons section on this page.

Attach the +ve pin to the +5v rail on the breadboard, then attach the x-axis to `A4`, y-axis to `A5`.

## Buttons

The code is currently configured to use pull-down resistors (I had some ones already with resistors already on), but it is relatively simple to make these pull-up, eliminating the need for a resistor. DM me if you need help: `danwillm#8254`

It will be refactored later to use pull-up resistors anyway.

If using pull-down, attach a wire before the resistor, which will be used as the signal wire. The wire after the resistor will be ground, and the other wire will be +ve. Use a 10k ohm resistor.

If you have a joystick button, mount this to `D2`.

Mount the "Trigger" button to `D3`.

Mount the "A" button to `D4`.

Attach the +ve to 5v and gnd to any ground pin.