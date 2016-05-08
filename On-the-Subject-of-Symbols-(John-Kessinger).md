#Introduction

Another staple of the game Keep Talking and Nobody Explodes is the symbol module. In the actual game the symbols would be projected directly onto 4 buttons which would recede when pressed. In the manual players would have 6 arrays of 7 symbols with repetitions for a total of 27 different symbols. Only one of the arrays contains all 4 symbols and so they should be pressed based on the order their symbols appear from top to bottom within that column. 

For our variation of it I used the Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) to display the symbols. Like the virtual version 4 symbols were generated but because the LCD could only store 8 custom characters symbols were created by combining 4 LCD segments into one with the spacing as shown below:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/lcd.PNG)  
Figure(1) LCD Symbol Position

8 custom characters were created in a way that they would connect together or otherwise show describable shapes. The 27 character I created then were imposed on the actual game manual symbols to create the desired list of arrays which would be constructed in separate functions within the game code.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Bomb-Difusal-Manual/Manual_page_6.PNG)
Figure(2) The Symbols Page in Our Difusal Manual

#Creating the Game

In creating the gamecode I started with the Adafruit_RGBLCDShield.h library example "Hello World" which demonstrated some of the basic functions of the shield such as button functionality and how to display variables and strings to various parts of the LCD screen. (https://github.com/Rivath/Final-Group-Project/tree/master/HelloWorld)

One of the biggest parts of this puzzle is the random choosing of both the columns and then the symbols within the columns. However this brought up the first issue as the Arduino rand() funstion is somewhat lacking and upon further experimentation I decided to try and find some other way to insure randomness.

https://programmingelectronics.com/using-random-numbers-with-arduino/
(Link discusses randomness with Arduino)

http://stackoverflow.com/questions/32413209/shuffle-an-array-in-arduino-software
(Actual Solution implemented in code and modified for this problem)

This array shuffling code was modified to fit the puzzle by using an integer array containing the integers from 0 to 5 to represent the columns and then 0 to 6 to represent the symbols within the columns. This ending up having the additional benefit of insuring that when choosing the symbols no symbol from the array would be picked twice as the code would simply select the indexes of the first 4 shuffled integers.

Each symbol has a 4 digit code assigned to it so I created several methods to keep track of what array contained what symbol and used it to call up and create the symbols desired using these methods which can be found in the added value section.

So now I was able to randomly assign and display the symbols I wanted so the next part is was to add as user input by using the buttons already a part of the LCD shield. 

To keep track of the order in which the buttons were clicked I used the button pressing example from the HelloWorld example to simply say if a button had been clicked or not. I then used a case statement based on the total number of entries to determine the order in which they were pressed by comparing if any of the other buttons had been clicked or not. Once the order was determined it was then compared to the values chosen by the array shuffler that was used to generate the symbols. Since the correct order would be from lowest to highest if the button order was correct then the array index would go from smallest to largest as well and could be checked by comparing the index values and whether they were smaller or greater. In each logic branch if the order pressed and order displayed was a match a series of varaibles would be changed from 0 to 1. If all of these variables added to 4 it indicated the correct order was entered and a "correct" message was displayed on the screen. No additional inputs would be accepted after this point.

#Added Value

The added value that I had was creating the symbol logic and the game code for both checking the order pressed and if the order pressed was correct. All code associated with generating the symbol images, determining the order, and finally checking the order based on addition array methods was written by myself. While the Hello World example gave me a start all the logic involved was created by myself. The only part not entirely mine were the parts that randomly shuffled the arrays allowing me to create a random generated game. 

#Conclusion
The majority of this puzzle was not implementing or controlling the embedded system but more coding oriented.