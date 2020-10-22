
Now you can plug in your battery pack to the circuit and remove the USB connection. To do this, we will have to change some of the wiring:
* Unplug the USB from your ESP32
* Plug the red wire of the battery pack into the power rail and the black wire of the battery pack into the ground rail
* Connect the battery power rail to the BAT pin on the ESP32

Be vary careful not to plug ground or power into anything but their associated pins (i.e. ground to ground and power to bat).
