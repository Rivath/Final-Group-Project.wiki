This side of the box outputs one of 16 four letter word in Morse code from an 8 ohm speaker. Each of these set words has a unique password that the user inputs via the 4 x 4 keypad. One user, which is in front of the box, will be able to hear the Morse code and figure out the pattern of dots and dashes the relay to the other user to decode. The person decoding, which is in front of the manual, then relays the password back to be entered. The user only has one attempt at entering the correct password, so there is no margin for error in inputting just as if it was a real bomb!

Figure 1:

![alt tag](https://github.com/Rivath/Final-Group-Project/blob/master/morse_code.png)



The Figure 1 shows how to decode Morse code into English letters. This was used to make the the function charToMorse(). This is a void method that calls for a char value. That char value is the variable that is inputted into the switch statement. Each letter is it's own case.

	// Character Conversion to Morse Code
	void CharToMorse(char letter) {
	  // Take the passed character and use a switch case to find the morse code for that character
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







