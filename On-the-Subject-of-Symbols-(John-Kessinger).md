Another staple of the game Keep Talking and Nobody Explodes is the symbol module. In the actual game the symbols would be projected directly onto 4 buttons which would recede when pressed. In the manual players would have 6 arrays of 7 symbols with repetitions for a total of 27 different symbols. Only one of the arrays contains all 4 symbols and so they should be pressed based on the order their symbols appear from top to bottom within that column. 

For our variation of it I used the Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) to display the symbols. Like the virtual version 4 symbols were generated but because the LCD could only store 8 custom characters symbols were created by combining 4 LCD segments into one with the spacing as shown below:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/lcd.PNG)  
Figure(1) LCD Symbol Position

8 custom characters were created in a way that they would connect together or otherwise show describable shapes. The 27 character I created then were imposed on the actual game manual symbols to create the desired list of arrays which would be constructed in separate functions within the game code.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Bomb-Difusal-Manual/Manual_page_6.PNG)
Figure(2) The Symbols Page in Our Difusal Manual

In creating the gamecode I started with the Adafruit_RGBLCDShield.h library example "Hello World" which demonstrated some of the basic functions of the shield such as button functionality and how to display variables and strings to various parts of the LCD screen.