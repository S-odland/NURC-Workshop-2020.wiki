Now that we have all the functionality we will need to create our motion sensor it's time to set the rest up. Now you can plug in your battery pack to the circuit and remove the USB connection. To do this, we will have to change some of the wiring:

* Unplug the USB from your ESP32
* Remove the wire connecting the power rails of the breadboard
     * Keep the ground wire because we will want common ground for the whole circuit
     * We will be have one rail be the battery voltage and the other rail being a 3V output of the ESP32
* Only the laser and bat pin should be hooked up to the battery voltage rail 
* Plug the red wire of the battery pack into the power rail and the black wire of the battery pack into the ground rail
* Connect the battery power rail to the BAT pin on the ESP32 (I've found that this also works by keeping the USB pin connected to the battery voltage)
* Remove the dot LED portion of the circuit
* Add the laser
     * Red wire to power rail and blue wire to ground rail
     * You can rotate the head of the laser to spread the laser beam that comes out of it. This ensures that the reflected light from the laser will hit the phototransistor
     * When we set up the motion sensor we will tape the laser in place
* IMPORTANT: never leave all the batteries in the battery pack when it's not plugged into the breadboard. Sometimes the pack might melt if you do that. So when you're not using the battery pack make sure to have at least one battery out. I just remove all the batteries just in case when I'm not using it

Be vary careful not to plug ground or power into anything but their associated pins (i.e. ground to ground and power to bat). If you burn out the ESP32 by putting power where it's not supposed to be we can't ship you another one.

Once that is done you can set up the Motion Sensor. I will leave how you want to do this up to you. But the way I did it was I tape the retroreflective tape to one side of my doorway and the taped the breadboard and battery pack to the other side. I taped the laser in place so that it was right next to the phototransistor and the reflected light would hit the phototransistor. The breadboard has tape on the back side, so you can just peel it off and stick the breadboard right onto the wall if you want. Otherwise you can just use regular tape. 

Then you've got your Motion Sensor. Feel free to expand on this and experiment and don't forget to look at other projects on NURC!!!

