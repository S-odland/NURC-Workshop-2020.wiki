The way you wire up the circuit will be dependent on the analog inputs and digital outputs you choose in your code for the ESP32. A pinout of the esp32 can be seen [here](https://github.com/S-odland/NURC-Workshop-2020/wiki/Wiring-up-the-Circuit). I Used A4 for the phototransistor, 21 for the dot LED and 14 for the red LED, but feel free to used any pins you'd like. For this section however, the laser will be replaced with a dot LED so we can read values from the phototransistor more readily. When we use the laser we won't be connecting its input to the ESP, just straight to the battery.

## Analog IO vs. Digital IO -- What's the Difference?

* Think of analog as a gradient of values which can vary from 0 - 1024 or to 4096 or another value depending in the input voltage
* Think of digital as on/off where it's either a 1 or 0 (1 is on, 0 is off)

A phototransistor will give a range of values and we want to read these values, therefore will be using an analog input. We want the laser to just be on or off, so we will use a digital output for this component. Specifying input vs. output will be done in the [Reading in Values from the Phototransistor ](https://github.com/S-odland/NURC-Workshop-2020/wiki/Reading-in-Values-from-the-Phototransistor) section.

## Wiring it all up

If you've read the Digital Output section of the google doc you should know how to wire up an LED, if not let's run through it real quick for an LED and phototransistor

LED (red and dot):
* Long lead = voltage in (digital out of ESp32)
* Short lead = voltage out (i.e. Ground)
* Connect a 330 ohm resistor to the ground side 

[LED Wiring](https://github.com/S-odland/NURC-Workshop-2020/blob/main/Images/LEDwiring.jpg)

Phototransistor:
* Short lead = voltage in
* Long lead = voltage out
* Connect a 10K ohm resistor to the ground side
* Connect the analog input to the ground side as well

[Phototransistor Wiring](https://github.com/S-odland/NURC-Workshop-2020/blob/main/Images/phototransistorWiring.jpg)

## Assembling the ESP32 Motion Sensor Circuit

In addition to the above steps you're going to have to:
* Connect the breadboard ground rail to the ESP32 GND pin
* Connect the breadboard power rail to the ESP32 USB pin
* Connect the ground and power rail on one side with a capacitor to reduce noise
* Connect the ground rails and power rails on either side with wires
* Add in the red LED, dot LED and phototransistor 
* Point the phototransistor and dot LED at each other as seen in the picture below

Below is how I have my circuit set up:

![](https://github.com/S-odland/NURC-Workshop-2020/blob/main/Images/phototransitorLEDcircuit.jpg)


## Very Very Import Note:

The wiring in this circuit is very messy. For a larger circuit this would not fly. Typically we would want to color code our digital ins and analog outs and make the length of the wires exactly what they need to be. I am using the wires you will be using, so for this simple circuit it is okay to not worry about how it looks so long as no exposed wires (the conductive part) touch each other. 

Once you've got this circuit wired up, feel free to move onto [Reading in Values from the Phototransistor](https://github.com/S-odland/NURC-Workshop-2020/wiki/Reading-in-Values-from-the-Phototransistor)