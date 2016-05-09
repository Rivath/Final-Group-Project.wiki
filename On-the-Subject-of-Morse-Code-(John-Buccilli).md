This side of the box outputs one of 16 four letter word in Morse code from an 8 ohm speaker. Each of these set words has a unique password that the user inputs via the 4 x 4 keypad. One user, which is in front of the box, will be able to hear the Morse code and figure out the pattern of dots and dashes the relay to the other user to decode. The person decoding, which is in front of the manual, then relays the password back to be entered. The user only has one attempt at entering the correct password, so there is no margin for error in inputting just as if it was a real bomb!

Figure 1:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/morse_code.png)


There are 3 functions that use tone() and noTone(): MorseDot(), MorseDash(), and Off(). MorseDot() and MorseDash() use the tone function and set global variables of dotLen, dashLen, and note. Off() calls for an integer for the amount of time the speaker will not produce sound. The note variable is set at 1200, dotLen to 200 (1/5 of a second), dashLen to 5 times dotLen (1 second), and pause to 7 times dotLen (7/5 of a second). The time delay for the Off() function is set to 200 or dotLen in charToMorse(). Pause is used between letters so the user can discern the outputted letters from each other. These values were found with trial and error to what sounded the clearest through the 8 ohm speaker. The 8 ohm speaker connects to the Arduino Mega via a digital pin and an example connection to an Uno is displayed in Figure 2.

Figure 2:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/arduino%20and%20speaker.jpg)

The Figure 1 shows how to decode Morse code into English letters. This was used to make the the function charToMorse(). This is a void method that calls for a char value. That char value is the variable that is inputted into the switch statement. Each letter is it's own case and calls MorseDot(), Off(), and/or MorseDash() to create the appropriate output defined in Figure 1.

	// Character Conversion to Morse Code
	void CharToMorse(char letter) {
	  // Take the passed char and uses a case statement give the Morse code value for that character
	  switch (letter) {

		case 'a':
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'b':
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'c':
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'd':
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'e':
		  MorseDot();
		  Off(200);
		  break;

		case 'f':
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'g':
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'h':
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'i':
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'j':
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'k':
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'l':
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'm':
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'n':
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'o':
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'p':
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 'q':
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'r':
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 's':
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;

		case 't':
		  MorseDash();
		  Off(200);
		  break;

		case 'u':
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'v':
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'w':
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'x':
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'y':
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  break;

		case 'z':
		  MorseDash();
		  Off(200);
		  MorseDash();
		  Off(200);
		  MorseDot();
		  Off(200);
		  MorseDot();
		  Off(200);
		  break;
		default:
		  break;
		  // default is a blank space
	  }
	}

As noted before there are 16 different words that can be outputted each with a unique password. In the program there are 2 global string variables: MorseCodeWord and password. These values are null or empty by default and are set by the randWord() function. randWord() is a void method that calls for an integer value. That value is entered into another switch, and each case sets the different values for MorseCodeWord and password.

	void randWord(int randNum) {
	  switch (randNum) {

		case 0:
		  MorseCodeWord = "ibex";
		  password = "5D21";
		  break;

		case 1:
		  MorseCodeWord = "kale";
		  password = "06AC";
		  break;

		case 2:
		  MorseCodeWord = "evil";
		  password = "9280";
		  break;

		case 3:
		  MorseCodeWord = "doom";
		  password = "7B91";
		  break;

		case 4:
		  MorseCodeWord = "coal";
		  password = "A86B";
		  break;

		case 5:
		  MorseCodeWord = "mark";
		  password = "1009";
		  break;

		case 6:
		  MorseCodeWord = "chew";
		  password = "4DB0";
		  break;

		case 7:
		  MorseCodeWord = "john";
		  password = "6CB5";
		  break;

		case 8:
		  MorseCodeWord = "bang";
		  password = "DAC3";
		  break;

		case 9:
		  MorseCodeWord = "tock";
		  password = "350D";
		  break;

		case 10:
		  MorseCodeWord = "tick";
		  password = "86A7";
		  break;

		case 11:
		  MorseCodeWord = "boom";
		  password = "C4B2";
		  break;

		case 12:
		  MorseCodeWord = "time";
		  password = "230A";
		  break;

		case 13:
		  MorseCodeWord = "wire";
		  password = "61D1";
		  break;

		case 14:
		  MorseCodeWord = "bomb";
		  password = "B392";
		  break;

		case 15:
		  MorseCodeWord = "done";
		  password = "9C14";
		  break;
	  }
	}


The passwords are entered via the 4 x 4 keypad. The button presses are what complete a connection sending a signal to the Arduino and is diagrammed in Figure 3.

Figure 3:


![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/hex-keypad-arduino.png)


The program uses the '*' to let the user hear the Morse code word with the keypad.getKey() function. The getKey() function allows the user input to be read to the Arudino. They can press the button to hear the word as many times as they need before the time expires. The Morse code word is outputted by the charToMorse() function after the button press. There is a for loop that uses the charAt() fuction with the charToMorse() function to output the letters of the word, then there is a call to the Off() function with a time delay of pause (7/5 of a second).

  	char startPress = keypad.getKey();
  	if (startPress == '*') { // User presses the '*' key to play the morse code word
    	toggle = 1;
    	if (toggle == 1) {
      	// Loop through the string and get each character one at a time until the end is reached
      	for (int i = 0; i < MorseCodeWord.length(); i++) {
        	// Call the subroutine to get the morse code equivalent for this character
        	CharToMorse(MorseCodeWord.charAt(i));
        	Off(pause);
      	}
      	toggle = 0;
    	}
  	}

The same getKey() function allows for the '#' key to act as the indicator key that the user is ready to attempt the password. Once the key is read another getKey() is called from the keypad.h header file. Then the waitForKey() function is used to signal that it is waiting for user input before it continues to the next instruction. There is a short delay put between to separate key entries. These entries are then saved to a char array named combo[]. After 4 key inputs are registered there is a for loop that compares the combo entered abd the set password. Each correct adds to a counter. If the counter is equal to 4 the speaker will output 5 mOrseDot() sounds and winMorse is set to 1, else the error count is incremented and the clock moves faster.



	  if (startPress == '#')  { // user presses the '#' key to signal that they are about to enter a password attempt
  	  char key = keypad.getKey(); // temp variable for user input

  	  //Key 1 of the password
  	  key = keypad.waitForKey();
  	  delay(dotLen);
  	  combo[0] = key;

  	 //Key 2
  	  key = keypad.waitForKey();
  	  delay(dotLen);
	
   	 combo[1] = key;

   	 //Key 3
   	 key = keypad.waitForKey();
   	 delay(dotLen);
   	 combo[2] = key;

   	 //Key 4
   	 key = keypad.waitForKey();
   	 delay(dotLen);
    	combo[3] = key;

    	//Compares users input to current password and outputs a green LED if the password is correct else it emits a tone
  	  for (int i = 0; i < 4; i++) {
     	 if (combo[i] == password.charAt(i)) { // Comparing passwords
     	   comboCorrect += 1;
    	  }
   	 }
 	   if (comboCorrect == 4) { // 5 Dots in a row after entering the password signifies a win
    	  MorseDot();
    	  MorseDot();
  	    MorseDot();
    	  MorseDot();
 	     MorseDot();
   	   winMorse = 1;
 	   }
 	   else { // else the errorcount is 1 and the clock moves faster
 	     errorCountMorse = 1;
 	   }
  	}

Added Value:

To use the keypad header file and the keypad itself I looked at the arduino examples with the keypad. 
I added the use of the key inputs to start the speaker creating sounds. Also the use of a key to signal the user is 
ready to input data. The use of the speaker was based off previous experience. The case and switch statement for
cahrToMorse() were added by me to set the alphabet of Morse code to the speaker output. The other case statement was added by
myself to set the unique passwords and Morse code words together. Other additions include loop logic and other basic
programming functions.

Demo Video: https://www.youtube.com/watch?v=u-RXUDLn1c0&feature=youtu.be