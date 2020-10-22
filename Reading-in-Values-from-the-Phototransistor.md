Now onto Functionality!! Here we will be programming our circuit, finding a threshold value for the phototransistor to know what something had passed in between the LED/Laser and the phototransistor. BLE communication will come later in this wiki.

We will be programming in Arduino IDE. If you don't have it downloaded [here](https://www.arduino.cc/en/Main/Software).

## Setting up Arduino

### Board

The ESP Board Library should come preinstalled with Arduino, if it isn't you can refer to [this](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/) link to install the board library. Once you know that you have it follow the below image to setup the our ESP32 as the board your programming.

![](https://github.com/S-odland/NURC-Workshop-2020/blob/main/Images/boardsManager.jpg)

### COM Port

Your COM port is the USB port that your ESP32 is plugged into. In Windows and Linux you can go to the device manager to find the COM port. For Mac you can go to “about this mac → more info → system report” to find the COM ports. If you are having trouble with this, google is your ally. Once you've found your port got to Tools --> Port and select your COM port. 

Once these have been done you are ready to program. 

## Writing the Code

Every C++ code written in Arduino will have a void setup() and a void loop() function. Setup() is where you declare pins and setup the serial and loop() is were your main code should be. 

Arduino has many functions to help with programming, [here](https://www.arduino.cc/reference/en/) is the link to their functions. The goal of the program here is to turn on the dot LED with a digital out pin, read values from the phototransistor with an analog in pin and turn on the red LED only when the phototransistor values drops below a threshold value. There are various code files in this repo, refer to [this](https://github.com/S-odland/NURC-Workshop-2020/blob/main/starterCode/starterCode.ino) code if you need help.

## Programming the ESP32

Once you've written your code, verify it so that you know there are no errors in your code my pressing the check button on the bar above your code in Arduino IDE. Once this has been done, click the right arrow button to program your board (make sure the board is plugged in and you have the right COM port and board selected!).

You can verify that your program functions as intended by printing values to the serial monitor (the magnifying glass looking button to the far right of Arduino IDE) or by flashing an LED when something happens. 

## Threshold Values for the Phototransistor

Once we have successfully programmed the board when can find threshold values. To do this, simply print out the values read from the phototransistor to the serial monitor and see what values you get when you block off the light going into the phototransistor from the dot LED.

Once you have all the above done feel free to move onto the [BLE Communication](https://github.com/S-odland/NURC-Workshop-2020/wiki/BLE-Communication) section of the Wiki.