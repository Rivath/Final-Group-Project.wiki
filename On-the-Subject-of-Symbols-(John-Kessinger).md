#Introduction

Another staple of the game Keep Talking and Nobody Explodes is the symbol module. In the actual game the symbols would be projected directly onto 4 buttons which would recede when pressed. In the manual players would have 6 arrays of 7 symbols with repetitions for a total of 27 different symbols. Only one of the arrays contains all 4 symbols and so they should be pressed based on the order their symbols appear from top to bottom within that column. 

For our variation of it we used the Adafruit 16x2 Character Display LCD Shield (https://www.adafruit.com/product/772) to display the symbols which used the MCP23017 i2c 16 input/output port expander to control the LED components of the screen. 

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/PCB.PNG)  
Figure (1) Eagle PCB Diagram of LCD Shield

Chip Datasheet: https://www.adafruit.com/datasheets/mcp23017.pdf 

The shield only uses 4 pins and can be wired as a breakout bored like so:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Symbol-Wiring.PNG)  
Figure (2) LCD Shield Wiring

Like the virtual version 4 symbols were generated but because the LCD could only store 8 custom characters symbols were created by combining 4 LCD segments into one with the spacing as shown below:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/lcd.PNG)  
Figure (3) LCD Symbol Position

8 custom characters were created in a way that they would connect together or otherwise show describable shapes. The 27 character I created then were imposed on the actual game manual symbols to create the desired list of arrays which would be constructed in separate functions within the game code.

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Bomb-Difusal-Manual/Manual_page_6.PNG)
Figure (4) The Symbols Page in Our Difusal Manual

#Creating the Game

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/20160508_142638.jpg)  
Figure(5) How the Game Looks

In creating the gamecode I started with the Adafruit_RGBLCDShield.h library example "Hello World" which demonstrated some of the basic functions of the shield such as button functionality and how to display variables and strings to various parts of the LCD screen. (https://github.com/Rivath/Final-Group-Project/blob/master/LCD-Shield-Libraries/Adafruit_RGB_LCD_Shield_Library_master/examples/HelloWorld/HelloWorld.ino)

One of the biggest parts of this puzzle is the random choosing of both the columns and then the symbols within the columns. However this brought up the first issue as the Arduino rand() function is somewhat lacking and upon further experimentation I decided to try and find some other way to insure randomness.

https://programmingelectronics.com/using-random-numbers-with-arduino/
(Link discusses randomness with Arduino)

http://stackoverflow.com/questions/32413209/shuffle-an-array-in-arduino-software
(Actual Solution implemented in code and modified for this problem)

This array shuffling code was modified to fit the puzzle by using an integer array containing the integers from 0 to 5 to represent the columns and then 0 to 6 to represent the symbols within the columns. This ending up having the additional benefit of insuring that when choosing the symbols no symbol from the array would be picked twice as the code would simply select the indexes of the first 4 shuffled integers.

Each symbol has a 4 digit code assigned to it so I created several methods to keep track of what array contained what symbol and used it to call up and create the symbols desired using these methods which can be found in the added value section.

So now I was able to randomly assign and display the symbols I wanted so the next part is was to add as user input by using the buttons already a part of the LCD shield. 

To keep track of the order in which the buttons were clicked I used the button pressing example from the Hello World example to simply say if a button had been clicked or not. I then used a case statement based on the total number of entries to determine the order in which they were pressed by comparing if any of the other buttons had been clicked or not. Once the order was determined and recorded as a variable it was compared to the values chosen by the array shuffler that was used to generate the symbols. Since the correct order would be from lowest to highest if the button order was correct then the array index would go from smallest to largest as well and could be checked by comparing the index values and whether they were smaller or greater. In each logic branch if the order pressed and order displayed was a match a series of variables would be changed from 0 to 1. If all of these variables added to 4 it indicated the correct order was entered and a "correct" message was displayed on the screen. No additional inputs would be accepted after this point. 

#The Code in Question:

	void symbolCreate_1(int part_1, int part_2, int part_3, int part_4) {
	  //symbol 1
	  lcd.setCursor(1, 0);
	  lcd.write(part_1);
	  lcd.setCursor(2, 0);
	  lcd.write(part_2);
	  lcd.setCursor(1, 1);
	  lcd.write(part_3);
	  lcd.setCursor(2, 1);
	  lcd.write(part_4);
	}

	void symbolCreate_2(int part_1, int part_2, int part_3, int part_4) {
	  //symbol 2
	  lcd.setCursor(5, 0);
	  lcd.write(part_1);
	  lcd.setCursor(6, 0);
	  lcd.write(part_2);
	  lcd.setCursor(5, 1);
	  lcd.write(part_3);
	  lcd.setCursor(6, 1);
	  lcd.write(part_4);
	}

	void symbolCreate_3(int part_1, int part_2, int part_3, int part_4) {
	  //symbol 3
	  lcd.setCursor(9, 0);
	  lcd.write(part_1);
	  lcd.setCursor(10, 0);
	  lcd.write(part_2);
	  lcd.setCursor(9, 1);
	  lcd.write(part_3);
	  lcd.setCursor(10, 1);
	  lcd.write(part_4);
	}

	void symbolCreate_4(int part_1, int part_2, int part_3, int part_4) {
	  //symbol 4
	  lcd.setCursor(13, 0);
	  lcd.write(part_1);
	  lcd.setCursor(14, 0);
	  lcd.write(part_2);
	  lcd.setCursor(13, 1);
	  lcd.write(part_3);
	  lcd.setCursor(14, 1);
	  lcd.write(part_4);
	}

	void array_1(int symbol) {
	  switch (symbol) {
		case 0: // 27
		  part_1 = 6;
		  part_2 = 7;
		  part_3 = 5;
		  part_4 = 4;
		  break;
		case 1: // 3
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 3;
		  part_4 = 2;
		  break;
		case 2: // 17
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 5;
		  part_4 = 7;
		  break;
		case 3: // 2
		  part_1 = 1;
		  part_2 = 0;
		  part_3 = 2;
		  part_4 = 3;
		  break;
		case 4: // 9
		  part_1 = 0;
		  part_2 = 6;
		  part_3 = 2;
		  part_4 = 4;
		  break;
		case 5: // 16
		  part_1 = 5;
		  part_2 = 7;
		  part_3 = 2;
		  part_4 = 3;
		  break;
		case 6: // 13
		  part_1 = 6;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 4;
		  break;
	  }
	}

	void array_2(int symbol) {
	  switch (symbol) {
		case 0: // 12
		  part_1 = 0;
		  part_2 = 6;
		  part_3 = 4;
		  part_4 = 3;
		  break;
		case 1: // 27
		  part_1 = 6;
		  part_2 = 7;
		  part_3 = 5;
		  part_4 = 4;
		  break;
		case 2: // 13
		  part_1 = 6;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 4;
		  break;
		case 3: // 4
		  part_1 = 1;
		  part_2 = 0;
		  part_3 = 3;
		  part_4 = 2;
		  break;
		case 4: // 1
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 3;
		  break;
		case 5: // 16
		  part_1 = 5;
		  part_2 = 7;
		  part_3 = 2;
		  part_4 = 3;
		  break;
		case 6: // 5
		  part_1 = 2;
		  part_2 = 3;
		  part_3 = 0;
		  part_4 = 1;
		  break;
	  }
	}

	void array_3(int symbol) {
	  switch (symbol) {
		case 0: // 18
		  part_1 = 5;
		  part_2 = 7;
		  part_3 = 5;
		  part_4 = 7;
		  break;
		case 1: // 26
		  part_1 = 5;
		  part_2 = 7;
		  part_3 = 4;
		  part_4 = 4;
		  break;
		case 2: // 4
		  part_1 = 1;
		  part_2 = 0;
		  part_3 = 3;
		  part_4 = 2;
		  break;
		case 3: // 7
		  part_1 = 0;
		  part_2 = 4;
		  part_3 = 2;
		  part_4 = 6;
		  break;
		case 4: // 11
		  part_1 = 5;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 7;
		  break;
		case 5: // 17
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 5;
		  part_4 = 7;
		  break;
		case 6: // 1
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 3;
		  break;
	  }
	}

	void array_4(int symbol) {
	  switch (symbol) {
		case 0: // 21
		  part_1 = 5;
		  part_2 = 7;
		  part_3 = 5;
		  part_4 = 7;
		  break;
		case 1: // 6
		  part_1 = 5;
		  part_2 = 7;
		  part_3 = 4;
		  part_4 = 4;
		  break;
		case 2: // 20
		  part_1 = 1;
		  part_2 = 0;
		  part_3 = 3;
		  part_4 = 2;
		  break;
		case 3: // 9
		  part_1 = 0;
		  part_2 = 4;
		  part_3 = 2;
		  part_4 = 6;
		  break;
		case 4: // 7
		  part_1 = 5;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 7;
		  break;
		case 5: // 5
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 5;
		  part_4 = 7;
		  break;
		case 6: // 10
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 3;
		  break;
	  }
	}

	void array_5(int symbol) {
	  switch (symbol) {
		case 0: // 14
		  part_1 = 6;
		  part_2 = 6;
		  part_3 = 4;
		  part_4 = 4;
		  break;
		case 1: // 10
		  part_1 = 0;
		  part_2 = 7;
		  part_3 = 5;
		  part_4 = 3;
		  break;
		case 2: // 20
		  part_1 = 0;
		  part_2 = 7;
		  part_3 = 2;
		  part_4 = 3;
		  break;
		case 3: // 15
		  part_1 = 4;
		  part_2 = 4;
		  part_3 = 6;
		  part_4 = 6;
		  break;
		case 4: // 6
		  part_1 = 4;
		  part_2 = 1;
		  part_3 = 6;
		  part_4 = 3;
		  break;
		case 5: // 24
		  part_1 = 4;
		  part_2 = 5;
		  part_3 = 6;
		  part_4 = 5;
		  break;
		case 6: // 8
		  part_1 = 6;
		  part_2 = 1;
		  part_3 = 4;
		  part_4 = 3;
		  break;
	  }
	}

	void array_6(int symbol) {
	  switch (symbol) {
		case 0: // 21
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 7;
		  break;
		case 1: // 12
		  part_1 = 0;
		  part_2 = 6;
		  part_3 = 4;
		  part_4 = 3;
		  break;
		case 2: // 22
		  part_1 = 0;
		  part_2 = 1;
		  part_3 = 5;
		  part_4 = 3;
		  break;
		case 3: // 23
		  part_1 = 5;
		  part_2 = 1;
		  part_3 = 2;
		  part_4 = 3;
		  break;
		case 4: // 14
		  part_1 = 6;
		  part_2 = 6;
		  part_3 = 4;
		  part_4 = 4;
		  break;
		case 5: // 19
		  part_1 = 7;
		  part_2 = 5;
		  part_3 = 7;
		  part_4 = 5;
		  break;
		case 6: // 25
		  part_1 = 6;
		  part_2 = 6;
		  part_3 = 5;
		  part_4 = 7;
		  break;
	  }
	}

	void orderPressed (int countSum, int countLeft, int countUp, int countRight) {
	  switch (countSum) {
		case 1:
		  if (countLeft == 1) {
			order_1 = 1;
		  }
		  else if (countUp == 1) {
			order_1 = 2;
		  }
		  else if (countRight == 1) {
			order_1 = 3;
		  }
		  else {
			order_1 = 4;
		  }
		  break;
		case 2:
		  if (order_1 != 1 && countLeft == 1) {
			order_2 = 1;
		  }
		  else if (order_1 != 2 && countUp == 1) {
			order_2 = 2;
		  }
		  else if (order_1 != 3 && countRight == 1) {
			order_2 = 3;
		  }
		  else {
			order_2 = 4;
		  }
		  break;
		case 3:
		  if (order_1 != 1 && order_2 != 1 && countLeft == 1) {
			order_3 = 1;
		  }
		  else if (order_1 != 2 && order_2 != 2 && countUp == 1) {
			order_3 = 2;
		  }
		  else if (order_1 != 3 && order_2 != 3 && countRight == 1) {
			order_3 = 3;
		  }
		  else {
			order_3 = 4;
		  }
		  break;
		case 4:
		  if (order_1 != 1 && order_2 != 1 && order_3 != 1 && countLeft == 1) {
			order_4 = 1;
		  }
		  else if (order_1 != 2 && order_2 != 2 && order_3 != 2 && countUp == 1) {
			order_4 = 2;
		  }
		  else if (order_1 != 3 && order_2 != 3 && order_4 != 3 && countRight == 1) {
			order_4 = 3;
		  }
		  else {
			order_4 = 4;
		  }
		  break;
	  }
	}

	void winCon (int order_1, int order_2, int order_3, int order_4, int symbol_1, int symbol_2, int symbol_3, int symbol_4) {
	  switch (order_1) {
		case 1:
		  if (symbol_1 < symbol_2 && symbol_1 < symbol_3  && symbol_1 < symbol_4) {
			correct_1 = 1;
		  }
		  break;
		case 2:
		  if (symbol_2 < symbol_1 && symbol_2 < symbol_3  && symbol_2 < symbol_4) {
			correct_1 = 1;
		  }
		  break;
		case 3:
		  if (symbol_3 < symbol_1 && symbol_3 < symbol_2  && symbol_3 < symbol_4) {
			correct_1 = 1;
		  }
		  break;
		case 4:
		  if (symbol_4 < symbol_1 && symbol_4 < symbol_2  && symbol_4 < symbol_3) {
			correct_1 = 1;
		  }
		  break;
	  }

	  switch (order_2) {
		case 1:
		  if (order_1 == 2 && symbol_1 < symbol_3 && symbol_1 < symbol_4) {
			correct_2 = 1;
		  }
		  if (order_1 == 3 && symbol_1 < symbol_2 && symbol_1 < symbol_4) {
			correct_2 = 1;
		  }
		  if (order_1 == 4 && symbol_1 < symbol_2 && symbol_1 < symbol_3) {
			correct_2 = 1;
		  }
		  break;
		case 2:
		  if (order_1 == 1 && symbol_2 < symbol_3 && symbol_2 < symbol_4) {
			correct_2 = 1;
		  }
		  if (order_1 == 3 && symbol_2 < symbol_1 && symbol_2 < symbol_4) {
			correct_2 = 1;
		  }
		  if (order_1 == 4 && symbol_2 < symbol_1 && symbol_2 < symbol_3) {
			correct_2 = 1;
		  }
		  break;
		case 3:
		  if (order_1 == 1 && symbol_3 < symbol_2 && symbol_3 < symbol_4) {
			correct_2 = 1;
		  }
		  if (order_1 == 2 && symbol_3 < symbol_1 && symbol_3 < symbol_4) {
			correct_2 = 1;
		  }
		  if (order_1 == 4 && symbol_3 < symbol_1 && symbol_3 < symbol_2) {
			correct_2 = 1;
		  }
		  break;
		case 4:
		  if (order_1 == 1 && symbol_4 < symbol_2 && symbol_4 < symbol_3) {
			correct_2 = 1;
		  }
		  if (order_1 == 2 && symbol_4 < symbol_1 && symbol_4 < symbol_3) {
			correct_2 = 1;
		  }
		  if (order_1 == 3 && symbol_4 < symbol_1 && symbol_4 < symbol_2) {
			correct_2 = 1;
		  }
		  break;
	  }

	  switch (order_3) {
		case 1:
		  if (order_4 == 2 && symbol_1 > symbol_3 && symbol_1 > symbol_4) {
			correct_3 = 1;
		  }
		  if (order_4 == 3 && symbol_1 > symbol_2 && symbol_1 > symbol_4) {
			correct_3 = 1;
		  }
		  if (order_4 == 4 && symbol_1 > symbol_2 && symbol_1 > symbol_3) {
			correct_3 = 1;
		  }
		  break;
		case 2:
		  if (order_4 == 1 && symbol_2 > symbol_3 && symbol_2 > symbol_4) {
			correct_3 = 1;
		  }
		  if (order_4 == 3 && symbol_2 > symbol_1 && symbol_2 > symbol_4) {
			correct_3 = 1;
		  }
		  if (order_4 == 4 && symbol_2 > symbol_1 && symbol_2 > symbol_3) {
			correct_3 = 1;
		  }
		  break;
		case 3:
		  if (order_4 == 1 && symbol_3 > symbol_2 && symbol_3 > symbol_4) {
			correct_3 = 1;
		  }
		  if (order_4 == 2 && symbol_3 > symbol_1 && symbol_3 > symbol_4) {
			correct_3 = 1;
		  }
		  if (order_4 == 4 && symbol_3 > symbol_1 && symbol_3 > symbol_2) {
			correct_3 = 1;
		  }
		  break;
		case 4:
		  if (order_4 == 1 && symbol_4 > symbol_2 && symbol_4 > symbol_3) {
			correct_3 = 1;
		  }
		  if (order_4 == 2 && symbol_4 > symbol_1 && symbol_4 > symbol_3) {
			correct_3 = 1;
		  }
		  if (order_4 == 3 && symbol_4 > symbol_1 && symbol_4 > symbol_2) {
			correct_3 = 1;
		  }
		  break;
	  }
	  switch (order_4) {
		case 1:
		  if (symbol_1 > symbol_2 && symbol_1 > symbol_3  && symbol_1 > symbol_4) {
			correct_4 = 1;
		  }
		  break;
		case 2:
		  if (symbol_2 > symbol_1 && symbol_2 > symbol_3  && symbol_2 > symbol_4) {
			correct_4 = 1;
		  }
		  break;
		case 3:
		  if (symbol_3 > symbol_1 && symbol_3 > symbol_2  && symbol_3 > symbol_4) {
			correct_4 = 1;
		  }
		  break;
		case 4:
		  if (symbol_4 > symbol_1 && symbol_4 > symbol_2  && symbol_4 > symbol_3) {
			correct_4 = 1;
		  }
		  break;
	  }
	  if (correct_1 == 1 && correct_2 == 1 && correct_3 == 1 && correct_4 == 1) {
		correctAll = 1;
	  }
	  else {
		countLeft = 0;
		countUp = 0;
		countRight = 0;
		countDown = 0;
		countSum = 0;
		order_1 = 0;
		order_2 = 0;
		order_3 = 0;
		order_4 = 0;
		orderPressed(countSum, countLeft, countUp, countRight);
		errorCountSymbols = 1;
	  }
	}

	and then within the setup() method:

	//this part assigns the correct parts needed to create the symbols selected
	if (symbolArray == 0) {
	array_1(symbol_1);
	symbolCreate_1(part_1, part_2, part_3, part_4);
	array_1(symbol_2);
	symbolCreate_2(part_1, part_2, part_3, part_4);
	array_1(symbol_3);
	symbolCreate_3(part_1, part_2, part_3, part_4);
	array_1(symbol_4);
	symbolCreate_4(part_1, part_2, part_3, part_4);
	}
	if (symbolArray == 1) {
	array_2(symbol_1);
	symbolCreate_1(part_1, part_2, part_3, part_4);
	array_2(symbol_2);
	symbolCreate_2(part_1, part_2, part_3, part_4);
	array_2(symbol_3);
	symbolCreate_3(part_1, part_2, part_3, part_4);
	array_2(symbol_4);
	symbolCreate_4(part_1, part_2, part_3, part_4);
	}
	if (symbolArray == 2) {
	array_3(symbol_1);
	symbolCreate_1(part_1, part_2, part_3, part_4);
	array_3(symbol_2);
	symbolCreate_2(part_1, part_2, part_3, part_4);
	array_3(symbol_3);
	symbolCreate_3(part_1, part_2, part_3, part_4);
	array_3(symbol_4);
	symbolCreate_4(part_1, part_2, part_3, part_4);
	}
	if (symbolArray == 3) {
	array_4(symbol_1);
	symbolCreate_1(part_1, part_2, part_3, part_4);
	array_4(symbol_2);
	symbolCreate_2(part_1, part_2, part_3, part_4);
	array_4(symbol_3);
	symbolCreate_3(part_1, part_2, part_3, part_4);
	array_4(symbol_4);
	symbolCreate_4(part_1, part_2, part_3, part_4);
	}
	if (symbolArray == 4) {
	array_5(symbol_1);
	symbolCreate_1(part_1, part_2, part_3, part_4);
	array_5(symbol_2);
	symbolCreate_2(part_1, part_2, part_3, part_4);
	array_5(symbol_3);
	symbolCreate_3(part_1, part_2, part_3, part_4);
	array_5(symbol_4);
	symbolCreate_4(part_1, part_2, part_3, part_4);
	}
	if (symbolArray == 5) {
	array_6(symbol_1);
	symbolCreate_1(part_1, part_2, part_3, part_4);
	array_6(symbol_2);
	symbolCreate_2(part_1, part_2, part_3, part_4);
	array_6(symbol_3);
	symbolCreate_3(part_1, part_2, part_3, part_4);
	array_6(symbol_4);
	symbolCreate_4(part_1, part_2, part_3, part_4);
	}


#Demonstration:
 (https://www.youtube.com/watch?v=XvvG4DbrLbs&feature=youtu.be)

Now normally there would be two people playing the game one looking at the bomb and one looking at the list so it would take longer to solve than how I demonstrated. At this point I had played the game so many times that I had created short names that I have come up with for the symbols shape such as "railroad tracks" or "lowercase d sorta of". This would be the sort of thing people would have to say to describe these particular symbols. The way the manual page list was constructed was in such a way that each symbol could be easily distinguished from another in each row and that no row contained the 4 same possible combination of symbols therefore giving me many possible combinations that are generated in such a way that the chance of getting a certain combination twice in a row was unlikely. Out of all the puzzles this one had the highest level of difficulty.


#Added Value

The added value that I had was creating the symbol logic and the game code for both checking the order pressed and if the order pressed was correct. All code associated with generating the symbol images, determining the order, and finally checking the order based on addition array methods were written by myself. While the Hello World example gave me a start all the logic involved to create a working game was created by myself. The only part not entirely mine were the parts that randomly shuffled the arrays allowing me to create a random generated game. I also worked with the top portion of the game which consisted of the countdown timer and button and merged the individual game codes into a single working Arduino iso.

#Conclusion

I have used this IC2 communicating LCD screen in every ECE 387 Project. The initial reason I wanted to work with this screen was so that I could give my code a monitor to project on demonstrating my own ideas of how to control and create embedded systems. The most challenging part that I had in this group project was definitely taking our individual games and combining them so that a single micro controller could manage every device in the most efficient manor so that our timed game ran smoothly. I am very happy that the game we imagined at the very beginning of the semester and the final version were very similar to each other. I only wished that I had chosen to start with the Arduino Mega sooner as we could have incorporated additional functions like levels of difficulty, a high score list, or different types of puzzles done on the same devices. We only realized towards the end of the semester that the limitation of memory on the Arduino Uno pretty much made the Mega our only option to run the game smoothly. We do plan to further improve this game prototype among ourselves with the hopes of showing the perfected version to the creators of the game on which it is based. 