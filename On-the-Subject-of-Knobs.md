## Introduction
This side of the cube features a variation of the Keep Talking and Nobody Explodes 'On the Subject of Knobs' puzzle. The idea behind the side is simple, turn a knob to the correct position determined by decoding the lights, and flip the switch to confirm. Selecting an incorrect position, just as other sides, will add a strike and increase the tick rate of the clock. Unlike the original game there are 5 different knob positions and 20 different combinations for lights making knob positions much more difficult to memorize, requiring help from the decoder. The second user will be given a picture of the different combination of lights and which way the knob should be turned for each as shown below.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/ECE387GroupProjectDesign2.png)
(Users Manual 'On the Subject of Knobs')

## How it Works
This side consists of 3 main components; a potentiometer, LEDs, and a switch. These are all controlled through use a an arduino. The potentiometer is hooked up to the arduino where the value of it's current resistance out of the total is read. The arduino uses a 10 light array of LEDs for output, displaying random patterns varying each time it is ran. Finally there is a switch which is as input for allowing to user to signal if they have completed positioning the knob.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/IMG_8431.jpg)
(Stand alone 'On the Subject of Knobs' set up)

Discuss the potentiometer
 
Discuss the lights.Next on the arudino 20 light sequences have been created and 4 assigned to each knob position. One of these light sequences will be chosen and random and sent to display on the LEDs. Once the user turns the knob and flips the switch the lights will either all light up indicating the user has correctly answered or turn off indicating a mistake has been made.  

Discuss the switch and win/fail condition

Find a link to a video demonstration below:
<a href="http://www.youtube.com/watch?feature=player_embedded&v=hkg6uxk4IM4
" target="_blank"><img src="http://img.youtube.com/vi/hkg6uxk4IM4/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>