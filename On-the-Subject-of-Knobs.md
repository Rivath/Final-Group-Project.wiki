## Introduction
This side of the cube features a variation of the Keep Talking and Nobody Explodes 'On the Subject of Knobs' puzzle. The idea behind the side is simple, turn a knob to the correct position determined by decoding the lights, and flip the switch to confirm. Selecting an incorrect position, just as other sides, will add a strike and increase the tick rate of the clock. Unlike the original game there are 5 different knob positions and 20 different combinations for lights making knob positions much more difficult to memorizing, requiring help from the decoder.

## How it Works
The side consists of 3 main components; a potentiometer, LEDs, and a switch. These are all controlled through use a an arduino. The potentiometer is hooked up to the arduino where the value of it's current resistance out of the total is read, ranging from 0-1023. Based off the values read and through some testing of the thresholds, the knob position can be split up into 5 regions, left, left-center, up, right, and right-center. 
Next on the arudino 20 lights sequences have been created and 4 assigned to each knob position. One of these light sequences will be chosen and random and sent to display on the LEDs. Once the user turns the knob and flips the switch the light with either all light up indicating the user has correctly answered or turn off indicating a mistake has been made.  

## The Code
  //Mark Sullivan
  
  int initialize = 0;
  int needPosition;//1 of 5 direction randomly calculated originally
  int knobPosition;//1 of 5 directions calculated each loop
  int knobPositionRead;//value read
  int switchPosition;//current position of switch
  int startingSwitchPosition;//initial position of switch
  int positionIndex;
  int thresh1 = 131;
  int thresh2 = 336;
  int thresh3 = 495;
  int thresh4 = 721;
  String lightsArray[20] = {"10001100","01010010","01001010","01100001",
                            "00010101","00001011","11000100","10000101",
                            "00000111","01000110","11010000","01100010",
                            "00101100","10100100","00100110","01100100",
                            "00010110","01000101","10100001","10101000"};
   
void setup() {
  Serial.begin(9600);
  pinMode(2,OUTPUT);
  pinMode(3,OUTPUT);
  pinMode(4,OUTPUT);
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  pinMode(7,OUTPUT);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  
}
 
void loop() {
  
  if(initialize ==0){ //set up lights initially
    randomSeed(analogRead(0));
    needPosition = random(0,4);
    positionIndex = random(0,4);
    startingSwitchPosition = digitalRead(13);
    for(int i = 0; i<8;i++){
      if(lightsArray[needPosition*4+positionIndex].charAt(i)=='1'){
        digitalWrite(i+2, HIGH);
      }
      else
        digitalWrite(i+2, LOW);
    }
    initialize =1;
  }

  knobPositionRead = analogRead(0);
  switchPosition = digitalRead(13);
  

  
  if(knobPositionRead<=thresh1){
    Serial.println("Left");
    knobPosition = 0;
  }
  else if(knobPositionRead>=thresh1 && knobPositionRead<=thresh2){
    Serial.println("Half Left");
    knobPosition = 1;
  }
  else if(knobPositionRead>=thresh2 && knobPositionRead<=thresh3){
    Serial.println("Up");
    knobPosition = 2;
  }
  else if(knobPositionRead>=thresh3 && knobPositionRead<=thresh4){
    Serial.println("Half Right");
    knobPosition = 3;
  }
  else{
    Serial.println("Right");
    knobPosition = 4;
  }

  if(switchPosition != startingSwitchPosition){
    startingSwitchPosition = !startingSwitchPosition;
    initialize = 0;
    if(knobPosition == needPosition){
      Serial.println("PASSSSSSSSSS");
      for(int i=1;i<8;i++)//turn on all LEDS
        digitalWrite(i+2, HIGH);
      //player passed
    }
    else{
      Serial.println("FAILLLLLLLLL");
      for(int i=1;i<8;i++)//turn off all LEDS
        digitalWrite(i+2, LOW);
      //player failed
    }
  }

 
  delay(800);
}