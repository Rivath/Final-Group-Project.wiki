This side of the box outputs one of 16 four letter word in Morse code from an 8 ohm speaker. Each of these set words has a unique password that the user inputs via the 4 x 4 keypad. One user, which is in front of the box, will be able to hear the Morse code and figure out the pattern of dots and dashes the relay to the other user to decode. The person decoding, which is in front of the manual, then relays the password back to be entered. The user only has one attempt at entering the correct password, so there is no margin for error in inputting just as if it was a real bomb!

Figure 1:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/morse_code.png)


There are 3 functions that use tone() and noTone(): MorseDot(), MorseDash(), and Off(). MorseDot() and MorseDash() use the tone function and set global variables of dotLen, dashLen, and note. Off() calls for an integer for the amount of time the speaker will not produce sound. The note variable is set at 1200, dotLen to 200 (1/5 of a second), dashLen to 5 times dotLen (1 second), and pause to 7 times dotLen (7/5 of a second). The time delay for the Off() function is set to 200 or dotLen in charToMorse(). Pause is used between letters so the user can discern the outputted letters from each other. These values were found with trial and error to what sounded the clearest through the 8 ohm speaker.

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







