Welcome to the Sparty-ROV wiki!

The purpose of this site is to create a Underwater-ROV that can be controlled with a joystick.  Then I will incorporate this project into my AP Physics classroom and they will be making their own SeaPerch ROV's as my class was awarded a grant for 5 kits.  Along with that we are going to hopefully, partake in SquareOne's UIVD competition, and/or MATE's competition.  Another plan is host a science night at the school to showcase. 

As of now I have a Parallax BASIC PSTAMP board, along with two motor controllers, as my freebie that I plan to hand over to my students at some point.  

I just ordered:
* Raspberry Pi 3 - Model B - ARMv8 with 1G RAM
* Adafruit TB6612 1.2A DC/Stepper Motor Driver Breakout Board
* MPL3115A2 - I2C Barometric Pressure/Altitude/Temperature Sensor
* Waterproof DS18B20 Digital temperature sensor + extras
* Aluminum Heat Sink for Raspberry Pi 3 - 15 x 15 x 15mm

The only thing I might need yet is a Adafruit Proto Shield for Arduino Kit - Stackable Version R3 one on the ROV and one on the dry side.  That I'll have to discover as I start working with the other material.  

My plan for the ROV is for the TOP SIDE to have:
* Joy-Stick (X,Y,Z)
* Joy-stick (To control Arm with Claw) - This will be added later with servos
* Button (Open/Close Claw)
* Button (Light On/Off)  

My plan for the ROV is for ON-BOARD to have:
* Thursters (Two-Forward/Backward, One-Up/Down, One-Lateral)
* Camera
* Lights (LEDS)
* Compass
* Pressure/Temp./Altitude (Internal)
* External Temp.
* Arm with Claw. (No arm yet but have a VEX Claw)
* Water leak detection (Save my electronics from getting fried hopefully)

The frame as of now is 1/2" PVC but can make a metal frame at some point.  I don't have the housing figured out for the on-board and am struggling with sending the digital signal down 2 wires of CAT cable and then get the sensor signals back.  Some other thoughts are to send the power down on a separate line which will affect the weight of the tether and overall buoyancy of the ROV.  

As far as coding goes I have experience from college and then have played around with enough that I can read and understand it but need to be careful when writing it as far as need to pay close attention.  I have found some code from similar projects here on GitHub and plan on modifying to match my needs.
