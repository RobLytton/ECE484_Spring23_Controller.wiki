This is the wiki for my Arduino game controller / console

I have 2 Arduinos in this project and a python script.

The first Arduino acts as a hand held controller. It has a joystick and 3 push buttons here is a schematic as well as the decorated controller:

<p align="center">
  <img width="600"  src= https://github.com/RobLytton/ECE484_Spring23_Controller/assets/92745408/cd3be1f6-f215-4376-9d0e-64e33a1f44f4>
</p>

<p align="center">
  <img width="600"  src= https://github.com/RobLytton/ECE484_Spring23_Controller/assets/92745408/58ac41f9-d19c-49ab-985b-66e042bf84d0>
</p>



The push buttons and joystick send inputs to the Arduino which are then sent as strings to the other Arduino with the Tx module

The second Arduino acts as the console which has an LED strip, and Speaker that plays different sounds as well as an LCD which in the future will be used to print data that is sent back to the Arduino through the python/java Here it the schematic of the console:

<p align="center">
  <img width="600"  src=https://github.com/RobLytton/ECE484_Spring23_Controller/assets/92745408/10a8d865-d022-4b8b-8573-d91cf4fa219a>
</p>

The Arduino then send a number to the serial port which is then determined by the python class as a command and is printed to the screen

Here is the video demo:
https://youtube.com/shorts/BdCtV_SKj5c?feature=share

