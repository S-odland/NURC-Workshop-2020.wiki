Up until now we have been solely communicating with our ESP32 via USB connection. Now we will implement Bluetooth (BLE) functionality so that our ESP32 does not need to be plugged into our computer to read values from the phototransistor.

## Setting up BLE on ESP32 and Arduino IDE

Refer to [this](https://github.com/S-odland/NURC-Workshop-2020/blob/main/BT_test/BT_test.ino) link for code on setting up Bluetooth for your ESP32.

There are two very important parts of Bluetooth communication that we’ll go over here. The first is pairing the ESP32 with your computer. In void setup(), SerialBT.begin(“MotionSense”) is the line of code that names the ESP32 and starts it up for you to pair. Once this line of code has compiled and built, navigate to your computer’s Bluetooth settings and pair with the ESP32. If you leave the name as MotionSense, that will be the name of the device, but feel free to change the name to whatever you would like. 

Once you have done this, find the COM port using the method described in the previous section. Once you have found the COM port of the Bluetooth connection, switch the COM port in Arduino IDE to the COM port and open up the serial monitor. If you loaded the BT_test.ino you should see “hello world” every second on the Bluetooth serial monitor and “checking” every second on the wired serial monitor. 

Now you can plug in your battery pack to the circuit and remove the USB connection. To do this, we will have to change some of the wiring:
* Unplug the USB from your ESP32
* Plug the red wire of the battery pack into the power rail and the black wire of the battery pack into the ground rail
* Connect the battery power rail to the BAT pin on the ESP32

Be vary careful not to plug ground or power into anything but their associated pins (i.e. ground to ground and power to bat).

Once this has been done, feel free to move onto the [Creating our Motion Sensor](https://github.com/S-odland/NURC-Workshop-2020/wiki/Creating-our-Motion-Sensor) section of the Wiki.