#Initial Puzzle

One of the puzzles associated with Keep Talking and Nobody Explodes bomb is wire cutting. In the video game, actual wires are cut depending on the order and color of the wires. However, for a tangible game this isn't actually possible due to the physical component of the wires requiring replacement after each game. Instead, we decided to go digital and create wires on a screen. This decision required some form of interaction with the screen so that the player could choose what wire they wanted cut based on the manual. Ultimately we ended up using a touch screen module for the Arduino Uno.

###Figure(1) Original Touch Screen Module
![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Wire-Cutting-Pictures/1.jpg)

###Figure(2) Touch Screen Schematic 
![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Wire-Cutting-Pictures/adafruit_products_tftshieldv2.png)

# Touch Screen

The specific module is the UNO R3 2.8 TFT Touch Screen with SD Card Socket for Arduino Board Module. It uses the ILI 9341 chipset as the main LCD display. The main problem with using this specific module is that it is a shield for the Arduino Uno, and when placed on the Arduino Uno only 4 pins where technically unused. Also none of those 4 pins where digital or analog, so the problem of using the Arduino to control the touchscreen and also communicate with another Arduino was not possible. So the first step to fixing this problem was turning the touchscreen shield into a touchscreen breakout, and then figuring which pins were simply header pins that were not needed for functionality. The size of the module itself prevents placing it simply on one breadboard, so we used two separate breadboards to be able to fit the pins on both breadboards. This placement also required bending the pins slightly due to the Arduino pin slots not being the same distance apart compared to a breadboard. However, we were successfully able to wire the board to make it into a breakout touchscreen. We also decided to leave some of the wires in front of the board to make it harder to see the actual screen. While it isn't completely realistic, wire cutting for a bomb should involve a lot of wires and precision would be expected to ensure the proper wire is cut.

###Figure(3) Breakout Touch Screen Modification)
![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Wire-Cutting-Pictures/2.jpg)

After some testing, we realized that we could free up several pins for use. There were 4 pins used for communicating with the micro SD card that we didn't plan on using, so we were able to use digital pins 10, 11, 12, and 13 on the Arduino if needed. More importantly, the analog pin A5 was not needed for the touchscreen module to function, which allowed for communication between the touchscreen micro controller and the main controller running the other three puzzles for the game. However, we didn't end up using the analog pin for communication, as it was more useful for seeding the randomseed() function. Instead, we found out that the SoftwareSerial pins, which are the digital pins 0 and 1 were also unused by the touchscreen. This meant that the Arduino Mega and the Arduino Uno could communicate via those two pins instead to make it communication easier. However, we had a great deal of difficulty communicating between the two different micro-controllers. After some consideration, we had to decide between using the Uno separate from the other game logic, or using a push button to control the signal for successful completion. Although it isn't the best solution, we decided to use a push button on the users end to send the puzzle complete or puzzle failure signal. We had originally thought about running all four modules on one Arduino Mega, but this was not possible due to specification of the touchscreen module for the Arduino Uno. Wiring the TFT module to the Mega would be extremely difficult and would also take up a significant amount of space compared to separating it from the Arduino Mega. Also, on the Arduino Uno running the touchscreen module code, approximately 80% - 85% of the storage was required to run the program. Luckily, the storage space was enough to handle the program, and didn't overload the Uno. In some versions of the code used, we hit around 95 % of the space used for the Uno.

###Figure(4) Storage Space for WireCutting Program 
![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Wire-Cutting-Pictures/3.png)


###Figure(5) Block Diagram for LCD Touch screen
![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Wire-Cutting-Pictures/4.png)



# Game Logic and Code


###Figure(6) Game Logic Tree for the wire cutting game
![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/Wire-Cutting-Pictures/5.PNG)

Now that the physical components were setup, the next part to complete was actually programming the puzzle to work on the touchscreen. Essentially, most of the programs running on the touchscreen module have a similar initial start. The modified libraries for the Adafruit_GFX.h, Adafruit_TFTLCD.h, and the Touchscreen.h libraries are all needed for proper communication with the module. After setting up the correct pin configurations for the LCD screen, and the correct pin configurations for receiving and interpreting the touch, the main program actually starts. The LCD screen uses the 5 of the 6 analog pins for reading, writing, and other functions like command. Two of the analog pins are used for acquiring the touch coordinates. Then the rest of the pins are either used for sending the signal to the screen or power pins. Through exploration, I've continued to find unnecessary pins. Now the important part of the code came from setting up all the variables to be random, or as close to random as possible. This randomness was one of the problems initially with this puzzle.

https://programmingelectronics.com/using-random-numbers-with-arduino/
(Link discusses randomness with Arduino)

http://stackoverflow.com/questions/32413209/shuffle-an-array-in-arduino-software
(Actual Solution implemented in code and modified for this problem)

For the WireCutting code, we decided on using an integer array containing the integers from 1 to 24 in it. Each number represented a different combination of characters that corresponded to wires of 4 different colors. After shuffling the array of integers, another random number would be used to index that array and select a number. This in itself was also a potential problem. Normally due to the lack of clock built into the Arduino Uno, the random() function is unable to generate random numbers with the same sketch. The random seed will be the same every time the random function is called, and thus will generate the same numbers repeatedly. This requires inputting a pseudo random value for the seed each time. If any analog pins are unused, the usual trick would utilize a analogRead() of that unused analog pin as the input for the randomSeed() function. Luckily, the one analog pin that we have open on the Arduino Uno isn't used for any other purpose, so it functions quite nicely for seeding the puzzles. An alternative solution for the random number generation would be through implementing a sort of clock. The clock would start at the beginning of the code and will only stop once the player has pressed a button to seed the randomness with that number. By taking the clock to extremely accurate degrees of measurement, the time it takes for the player to press the button each time should be different. Using the micros() function to keep track of this time will be a good input for randomSeed() function. The reason that this is necessary with the Arduino micro-controller is the lack of clock built into it like a normal computer. The clock is normally used for randomness in computers, and without this clock, a variety of measures to ensure randomness must be taken, either though seeding or creating a pseudo clock.

	//Game Logic Tree
	  //Situation with at least one wire that is Red and the last wire being Green
	  if ((wire1 == 'R' | wire2 == 'R' | wire3 == 'R' | wire4 == 'R') & wire4 == 'G')
	  {
		correctWire = 4;
		Serial.println("Last 1");//Cut Last Wire
	  }
	  //Situation with at least one wire that is Red and the last wire isn't Green and a blue wire
	  else if ((wire1 == 'R' | wire2 == 'R' | wire3 == 'R' | wire4 == 'R') & wire4 != 'G')
	  {
		int blueWireCount = 0;
		if (wire1 == 'B')
		{
		  blueWireCount++;
		}

		if (wire2 == 'B')
		{
		  blueWireCount++;
		}

		if (wire3 == 'B')
		{
		  blueWireCount++;
		}

		if (wire4 == 'B')
		{
		  blueWireCount++;
		}


		if (blueWireCount <= 1)
		{
		  correctWire = 3;
		  Serial.println("Third 2");//Cut Third Wire
		}

		else if (blueWireCount > 1)
		{
		  if (wire4 == 'B')
		  {
			correctWire = 4;
		  }

		  else if (wire3 == 'B')
		  {
			correctWire = 3;
		  }

		  else if (wire2 == 'B')
		  {
			correctWire = 2;
		  }

		  else
		  {
			correctWire = 1;
		  }
		  Serial.println("Last Blue 3");//Cut Last Blue wire
		}
	  }
	  //Situation for no Red wires and the last wire is yellow
	  else if ((wire1 != 'R' & wire2 != 'R' & wire3 != 'R' & wire4 != 'R') & wire4 == 'Y')
	  {
		correctWire = 1;
		Serial.println("First 4");//Cut First Wire
	  }
	  //Covers all other situations
	  else
	  {
		int blueWireCount = 0;
		if (wire1 == 'B')
		{
		  blueWireCount++;
		}

		if (wire2 == 'B')
		{
		  blueWireCount++;
		}

		if (wire3 == 'B')
		{
		  blueWireCount++;
		}

		if (wire4 == 'B')
		{
		  blueWireCount++;
		}

		int yellowWireCount = 0;
		if (wire1 == 'Y')
		{
		  yellowWireCount++;
		}

		if (wire2 == 'Y')
		{
		  yellowWireCount++;
		}

		if (wire3 == 'Y')
		{
		  yellowWireCount++;
		}
		if (wire4 == 'Y')
		{
		  yellowWireCount++;
		}

		Serial.println(blueWireCount);
		if (blueWireCount == 1)
		{
		  correctWire = 2;
		  Serial.println("Second 5");//Cut the Second Wire
		}

		else if (blueWireCount != 1)
		{
		  if (yellowWireCount > 1)
		  {
			correctWire = 4;
			Serial.println("Last 6");//Cut the Fourth Wire
		  }

		  else
		  {
			correctWire = 2;
			Serial.println("Second 7");//Cut the Second Wire
		  }
		}
	  }

(Game Logic Code)

After acquiring this number, several methods would be called to generate the pattern of wires for the touch screen. The first method determines what color wires to generate on the touchscreen. After that method, a second method is called to determine the actual color to paint the wire in terms of the hex value for the color. After that sequence, the correct wire to be cut is determined through a long list of branching if statements to determine the correct wire position depending on the game criteria. This value is stored in an integer variable to be checked later after a wire has been cut. Now that all the variable setup has been established, the initial board is painted to the touchscreen, with each wire painted in the correct order. Now the code enters the loop part to wait for a cut to be made. The touchscreen keeps track of the position via a coordinate system of x,y, and z. The x and y coordinates are used for position on the screen, depending on the rotation and orientation of the screen. The z coordinate is used for pressure and usually the threshold of pressure is never really an issue for detecting the touch on the screen. However, one of the more tedious parts is determining the actual x and y coordinates of the wires and other objects on the screen. This difficulty comes from the differences from the actual objects initial parameters called to create the object and the actual x and y coordinates. This discrepancy is why the debug is turned on so that the x and y coordinates are displayed for the screen. After some trial and error, the appropriate threshold for the x and y coordinates are hard coded into the four if statements for each wire. Once the wire has been cut, the value of the wire cut is compared to the value of the correct wire to be cut. If the correct wire has been cut, then the puzzle has been solved and the winning screen will be displayed to the player. This information will be transmitted to the Arduino Mega via push buttons pressed by the player. One of the push buttons will control the win signal, and the other controls the failure signal. Obviously this implementation has some flaws, but it circumvents the difficulties our group has been having with the timing of serial communication between Arduinos. If the incorrect wire has been cut, then the wires are reset to get a completely new wire combination. Also, the variable to store the number of errors is incremented. The errors variable and the Boolean variable for determining if the game is over would be sent to the Arduino Mega to adjust the game situation.

# Added Value

The total added value that I had was creating the code for the wire cutting. All the code associated with creating and drawing the wires, and the game logic was generated by myself in code. The only part borrowed was from the initialization in the example code found with the libraries and the random array shuffling code used. Everything else in terms of the game logic and wire generation was developed for the project by myself.

# Conclusion

Overall, the wire cutting part was difficult to implement, but successful at the end of the project. Hopefully, if we improve upon this project, we can achieve communication between the Arduino Mega and the Arduino Uno to have even better cohesiveness with the game flow. However, at the moment, there are no perceptible flaws with the game by itself or in the embedded final system.

DEMO
https://www.youtube.com/watch?v=5Ji2PBJqB5Y (No Talking)
https://www.youtube.com/watch?v=nxF-HtS_8zA (Talking)

Other Sources
http://forum.arduino.cc/index.php?topic=292777.0

Similar Documentation
https://learn.adafruit.com/downloads/pdf/adafruit-2-8-tft-touch-shield-v2.pdf