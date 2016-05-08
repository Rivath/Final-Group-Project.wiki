## Introduction
This side of the cube features a variation of the Keep Talking and Nobody Explodes 'On the Subject of Knobs' puzzle. The idea behind the side is simple, turn a knob to the correct position determined by decoding the lights, and flip the switch to confirm. Selecting an incorrect position, just as other sides, will add a strike and increase the tick rate of the clock. Unlike the original game there are 5 different knob positions and 20 different combinations for lights making knob positions much more difficult to memorize, requiring help from the decoder. The second user will be given a picture of the different combination of lights and which way the knob should be turned for each as shown below.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/ECE387GroupProjectDesign2.png)
(Users Manual 'On the Subject of Knobs')

## How it Works
This side consists of 3 main components; a potentiometer, LEDs, and a switch. These are all controlled through use a an arduino. The potentiometer is hooked up to the arduino where the value of its current resistance out of the total is read. The arduino uses a 10 light array of LEDs for output, displaying random patterns varying each time it is ran. Finally there is a switch which is as input for allowing to user to signal if they have completed positioning the knob.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/IMG_8431.jpg)
(Stand alone 'On the Subject of Knobs' set up)

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/knobCircuitDiagram.png)
('On the Subject of Knobs' circuit diagram)

The potentiometer is the device that looks like a knob on the side. A potentiometer is just a variable resistor that can be used, in our case, to smoothly adjust and read in different values. The potentiometer is supplied power and ground and the middle pin is hooked up to an analog pin on the arduino. The value read in on the arduino can range anywhere from 0 to 1023. We want the user to be able to adjust the knob to understandable positions which was chosen to be left, top-left, up, top-right, and right. Each position will correspond to a range of different values. That means the first step is to determine the thresholds for each position which can be done by turning the knob to the extremes, printing the values to the screen, and recording it. In the code if-statements were used comparing current position and thresholds to find the readable position the knob is in. This values is later used to see if it is the correct position.  

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/IMG_8433.jpg)
(Up close of knob and switch)
 
Next on the arudino is a 10 light array of LEDs, 8 of which are used. Each light is hooked up to a different digital pin on the arduino and is in series with a 220 Ohm resistor. To operate these, 20, 8-length light sequences have been created and 4 of those sequences assigned to each knob position, the 20 light combinations are shown in the code below. One of these light sequences will be chosen at random and be sent to display on the LEDs when the arduino is started. Once the user turns the knob and flips the switch the lights will either all light up indicating the user has correctly answered or the lights will flash once indicating you answered incorrectly. Turning on/off all the lights is as simple as looping through 8 numbers and selecting the pin corresponding to the loop count and adjusting the light. Additionally on a wrong answer a tick will be added to the error count speeding up the countdown. 

`String lightsArray[20] = {"10001100", "01010010", "01001010", "01100001",`
                          `"00010101", "00001011", "11000100", "10000101",`
                          `"00000111", "01000110", "11010000", "01100010",`
                          `"00101100", "10100100", "00100110", "01100100",`
                          `"00010110", "01000101", "10100001", "10101000"`
                         `};`



The final piece of the device is a simple switch. The switches function in the game is to allow the user to submit their answer. If the user flips the switch to the opposite position it currently is, the win condition will be checked. This works from either starting position, just flipping the switch to a new position will accept the answer.The switch is simply connected between power and ground and one pin to an arduino digital pin. The switch will either allow current to flow or it will not. When the arduino reads the digital pin it will either see 1 or 0. When the program is started the original position of the switch is recorded. Then on every loop the pin is re-read and if the position is not the same it goes and checks the win position. At the same time it will reset the original switch position to the new position.


As stated before there are ways to receive a strike on the side. If the knob is not in the correct position corresponding to the lights when the switch is flipped, the error count will be incremented. There is only one correct position of the knob so it is important to make sure the knob is correct before flipping the switch. If the knob is at the correct position then, as stated before, all the lights will light up. The lights will remain this way until the end of the game.

A link to the full code: [knobCode](https://github.com/Rivath/Final-Group-Project/blob/master/Added-Value/Knob-Mark_Sullivan/knobCode.ino)

##Issues
There were no real problems in developing the 'On the Subject of Knobs' puzzle but there were a couple speed bumps. The first issue was figuring how to turn on the correct lights once a light array was selected without having to create an individuals if-statement for each light. This was solved by plugging the lights in in order on the arduino which allows the ability to loop through a for-loop easily turning on or off each light. Another small snag that occurred in multiple instances was the threshold changes in knob position. The only real way to section of knob position was by setting the thresholds of resistance values the arduino would read as shown in the code above. The problem that would occur is changing from test arduino to final arduino, and then even changing the arduino pin, varied these values drastically. This just created a bit of tedious work resetting the thresholds, but no real issue.

##Added Value
There were not added libraries to the section so any real game logic here was created by me. To summarize what was added was first the ability to detect which direction the knob was in and respond accordingly. A random sequence of lights is chosen from 20 different possible lights, randomly seeded with time to actually appear random. I made it possible to flip the switch in either direction to accept the input. The program was finally able to compare the input with the expected input and display a result through LEDs and penalize the user if incorrect.

##Conclusion
The puzzle turned out just as first intended which is always good. Everything went fairly smooth and when combined with the rest of the puzzles created a genuinely fun game. Along the way there were unforeseen issues that arross but as a team we were able to discuss and solve everything. Combining everything together took the most time and effort but in the end it all worked out. Below is a video demonstration of my side for the puzzle 'On the Subject of Knobs'. 

<a href="http://www.youtube.com/watch?feature=player_embedded&v=hkg6uxk4IM4
" target="_blank"><img src="http://img.youtube.com/vi/hkg6uxk4IM4/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>