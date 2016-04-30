One of the puzzles associated with Keep Talking and Nobody Explodes bomb is wire cutting. In the video game, actual wires are cut depending the order and color of the wires. However, for a physical game this isn't actually possible due to the physical component of the wires requiring replacement after game. Instead, we decided to go digital and create wires on a screen. This decision required some form of interaction with the screen so that the player could choose what wire they wanted cut based on the manual. Ultimately we ended up using a touch screen module for the Arduino Uno.

http://imgur.com/UijDp27
Figure(1) Original Touch Screen Module

The specific module is the UNO R3 2.8 TFT Touch Screen with SD Card Socket for Arduino Board Module. It uses the ILI 9341 chipset as the main LCD display. The main problem with using this specific module is that it is a shield for the Arduino Uno, and when placed on the Arduino Uno only 4 pins where technically unused. Also none of those 4 pins where digital or analog, so the problem of using the Arduino to control the touchscreen and and also communicate with another Arduino was not possible. So the first step to fixing this problem was turning the touchscreen shield into a touchscreen breakout, and then figuring which pins were simply header pins that were not needed for functionality. The size of the module itself prevents placing it simply on one breadboard, so we used two separate breadboards to be able to fit the pins on both breadboard. This placement also required bending the pins slightly due to the arduino pin slots not being the same length distribution of a breadboard. However, we were successfully able to wire the board to make it into a breakout touchscreen. We also decided to leave some of the wires in front of the board to make it harder to see the actual screen. While it isn't completely realistic, wire cutting for a bomb should involve a lot of wires and precision would be expected to ensure the proper wire is cut.

http://imgur.com/sDLErWr
Figure(2) Breakout Touch Screen Modification

After some testing, we realized that we could free up 5 pins for use. There were 4 pins used for communicating with the micro SD card that we didn't plan on using, so we were able to use digital pins 10, 11, 12, and 13 on the arduino. More importantly, was the analog pin A5 that was not needed for the touchscreen module to function, which allowed for communication between the touchscreen micro controller and the main controller running the other three puzzles for the game. We had originally though about running all four modules on one Arduino Mega, but this was not possible due to size constraints. On the Arduino Uno running the touchscreen module code, approximately 80% - 85% of the storage was required to run the program.

http://imgur.com/iXE639H 
Figure(3) Storage Space for WireCutting Program 

Now that the physical components were setup, the next part to complete was actually programming the puzzle. Essentially, most of the programs running on the touchscreen module have a similar initial start. The modified libraries for the Adafruit_GFX.h, Adafruit_TFTLCD.h, and the Touchscreen.h libraries are all needed for proper communication with the module. After setting up the correct pin configurations for the LCD screen, and the correct pin configurations for receiving and interpreting the touch, the main program actually starts. One of the problems initially with this puzzle was establishing randomness. 

https://programmingelectronics.com/using-random-numbers-with-arduino/
(Link discusses randomness with Arduino)

http://stackoverflow.com/questions/32413209/shuffle-an-array-in-arduino-software
(Actual Solution implemented in code and modified for this problem)

For the WireCutting code, we decided on using an integer array containing the integers from 1 to 24 in it. Each number represented a different combination of characters that corresponded to wires of 4 different colors. After shuffling the array of integers, another random number would be used to index that array and select a number. After acquiring this number, several methods would be called to generate the pattern of wires for the touch screen. The first method determines what color wires to generate on the touchscreen. After that method, a second method is called to determine the actual color to paint the wire in terms of the hex value for the color. After that sequence, the correct wire to be cut is determined through a long list of branching if statements to determine the correct wire position depending on the game criteria. This value is stored in an integer variable to be checked later after a wire has been cut. Now that all the variable setup has been established, the initial board is painted to the touchscreen, with each wire painted in the correct order. Now the code enters the loop part to wait for a cut to be made. 




DEMO
https://www.youtube.com/watch?v=5Ji2PBJqB5Y
