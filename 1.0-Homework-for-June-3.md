## First Code Test

This is the example Code from the HW assignment:

`
       
        /* 
        * Using Arduino to control half an H-bridge and one motor
        * 
        * This program corresponds to the schematic here:
        * http://teachmetomake.com/wordpress/arduino-tutorial-h-bridge#Controlling_the_H-bridge_from_an_Arduino
        */
        // Control pins for the left half of the H-bridge
        // The "const" keyword prevents these variables from changing
      
      const int enable1 = 6; // PWM pin for speed control
      const int in1 = 4;
      const int in2 = 2;
 
     void setup () {
        pinMode( enable1, OUTPUT);
        pinMode( in1, OUTPUT);
        pinMode( in2, OUTPUT);
        Serial.begin(9600);
     }
 
     void loop () {
 
       Serial.print("Motor full speed in one direction");
       digitalWrite (in1, HIGH);
       digitalWrite (in2, LOW);
       digitalWrite (enable1, HIGH);
       delay (2000); // wait for humans to enjoy the motor turning
 
       Serial.print("Turning motor off");
       digitalWrite (enable1, LOW);
       // let the motor coast to a stop
       // and for humans to notice it
       delay (2000);
 
       Serial.print("Motor half speed in the other direction");
       digitalWrite (in1, LOW);
       digitalWrite (in2, HIGH);
       // this might be too slow. 
       //If motor doesn't turn, use a bigger number
       analogWrite (enable1, 128); 
       delay (2000); // wait for humans to enjoy the motor turning
 
     }
`

It seemed to work fine.  My left wheel turned forward first, then backward.

## Second Code Test
Code I used:

`

      /*
      * Using Arduino to control half an H-bridge and one motor
      * 
      * This program corresponds to the schematic here:
      * http://teachmetomake.com/wordpress/arduino-tutorial-h-bridge#Controlling_the_H-bridge_from_an_Arduino
      */
 
     // Control pins for the left half of the H-bridge
     // The "const" keyword prevents these variables from changing
     const int enable1 = 6; // PWM pin for speed control
     const int in1 = 4;
     const int in2 = 2;

     // Control pins for the right half of the H-bridge
     // The "const" keyword prevents these variables from changing
     const int enable2 = 9; // PWM pin for speed control
     const int in3 = 8;
     const int in4 = 7;
 
     void setup () {
        pinMode( enable1, OUTPUT);
        pinMode( in1, OUTPUT);
        pinMode( in2, OUTPUT);
        pinMode( enable2, OUTPUT);
        pinMode( in3, OUTPUT);
        pinMode( in4, OUTPUT);
        Serial.begin(9600);
     }
 
     void loop () {
 
        Serial.print("Motor full speed in one direction");
        digitalWrite (in1, HIGH);
        digitalWrite (in2, LOW);
        digitalWrite (enable1, HIGH);
        delay (2000); // wait for humans to enjoy the motor turning
 
        Serial.print("Turning motor off");
        digitalWrite (enable1, LOW);
        // let the motor coast to a stop
        // and for humans to notice it
        delay (2000);
 
        Serial.print("Motor half speed in the other direction");
        digitalWrite (in1, LOW);
        digitalWrite (in2, HIGH);
        // this might be too slow. 
        //If motor doesn't turn, use a bigger number
        analogWrite (enable1, 128); 
        delay (2000); // wait for humans to enjoy the motor turning

        Serial.print("Motor full speed in one direction");
        digitalWrite (in3, HIGH);
        digitalWrite (in4, LOW);
        digitalWrite (enable2, HIGH);
        delay (2000); // wait for humans to enjoy the motor turning
 
        Serial.print("Turning motor off");
        digitalWrite (enable2, LOW);
        // let the motor coast to a stop
        // and for humans to notice it
        delay (2000);

   
        Serial.print("Motor half speed in the other direction");
        digitalWrite (in3, LOW);
        digitalWrite (in4, HIGH);
        // this might be too slow. 
        //If motor doesn't turn, use a bigger number
        analogWrite (enable2, 128); 
        delay (2000); // wait for humans to enjoy the motor turning
 
     }
`

Both wheels turned, but I forgot to put in a stop for the left wheel, while the right wheel was testing. D'oh!
I went back and fixed it!
Then I found I had forgot to put in the Stop for the Right Wheel! Oi vey!
I fixed it.
Here's the code:

`

      /*
      * Using Arduino to control half an H-bridge and one motor
      * 
      * This program corresponds to the schematic here:
      * http://teachmetomake.com/wordpress/arduino-tutorial-h-bridge#Controlling_the_H-bridge_from_an_Arduino
      */
 
      // Control pins for the left half of the H-bridge
      // The "const" keyword prevents these variables from changing
      const int enable1 = 6; // PWM pin for speed control
      const int in1 = 4;
      const int in2 = 2;

      // Control pins for the right half of the H-bridge
      // The "const" keyword prevents these variables from changing
      const int enable2 = 9; // PWM pin for speed control
      const int in3 = 8;
      const int in4 = 7;
 
      void setup () {
         pinMode( enable1, OUTPUT);
         pinMode( in1, OUTPUT);
         pinMode( in2, OUTPUT);
         pinMode( enable2, OUTPUT);
         pinMode( in3, OUTPUT);
         pinMode( in4, OUTPUT);
         Serial.begin(9600);
      }
 
      void loop () {
 
         Serial.print("Motor full speed in one direction"); //left motor goes forward to start
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         digitalWrite (enable1, HIGH);
         delay (2000); // wait for humans to enjoy the motor turning
 
         Serial.print("Turning motor off");
         digitalWrite (enable1, LOW);
         // let the motor coast to a stop
         // and for humans to notice it
         delay (2000);
 
         Serial.print("Motor half speed in the other direction");
         digitalWrite (in1, LOW);
         digitalWrite (in2, HIGH);
         // this might be too slow. 
         //If motor doesn't turn, use a bigger number
         analogWrite (enable1, 128); 
         delay (2000); // wait for humans to enjoy the motor turning

         Serial.print("Turning motor off");
         digitalWrite (enable1, LOW);
         // let the motor coast to a stop
         // and for humans to notice it
         delay (2000); 
         //end of left motor commands

         Serial.print("Motor full speed in one direction"); //begins testing of right motor
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, HIGH);
         delay (2000); // wait for humans to enjoy the motor turning
  
         Serial.print("Turning motor off");
         digitalWrite (enable2, LOW);
         // let the motor coast to a stop
         // and for humans to notice it
         delay (2000);
   
         Serial.print("Motor half speed in the other direction");
         digitalWrite (in3, LOW);
         digitalWrite (in4, HIGH);
         // this might be too slow. 
         //If motor doesn't turn, use a bigger number
         analogWrite (enable2, 128); 
         delay (2000); // wait for humans to enjoy the motor turning

         Serial.print("Turning motor off");
         digitalWrite (enable2, LOW);
         // let the motor coast to a stop
         // and for humans to notice it
         delay (2000);
         //end Right wheel test
 
      }
`

Fortunately, both motors seem to be turning in the same direction from the beginning.  Yay!

I did double check the code for the right wheel by copy-and-pasting the setup and that portion of the code into a new sketch, where I found the dummy mistake I mentioned earlier.

This is the code I used for that (after I fixed it)

`

      /*
       * Using Arduino to control half an H-bridge and one motor
       * 
       * This program corresponds to the schematic here:
       * http://teachmetomake.com/wordpress/arduino-tutorial-h-bridge#Controlling_the_H-bridge_from_an_Arduino
      */
 
      // Control pins for the left half of the H-bridge
      // The "const" keyword prevents these variables from changing
      const int enable1 = 6; // PWM pin for speed control
      const int in1 = 4;
      const int in2 = 2;

      // Control pins for the right half of the H-bridge
      // The "const" keyword prevents these variables from changing
      const int enable2 = 9; // PWM pin for speed control
      const int in3 = 8;
      const int in4 = 7;
 
      void setup () {
         pinMode( enable1, OUTPUT);
         pinMode( in1, OUTPUT);
         pinMode( in2, OUTPUT);
         pinMode( enable2, OUTPUT);
         pinMode( in3, OUTPUT);
         pinMode( in4, OUTPUT);
         Serial.begin(9600);
      }
 
      void loop () {

         Serial.print("Motor full speed in one direction"); //begins testing of right motor
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, HIGH);
         delay (2000); // wait for humans to enjoy the motor turning
  
         Serial.print("Turning motor off");
         digitalWrite (enable2, LOW);
         // let the motor coast to a stop
         // and for humans to notice it
         delay (2000);
   
         Serial.print("Motor half speed in the other direction");
         digitalWrite (in3, LOW);
         digitalWrite (in4, HIGH);
         // this might be too slow. 
         //If motor doesn't turn, use a bigger number
         analogWrite (enable2, 128); 
         delay (2000); // wait for humans to enjoy the motor turning

         Serial.print("Turning motor off");
         digitalWrite (enable2, LOW);
         // let the motor coast to a stop
         // and for humans to notice it
         delay (2000);
         //end Right wheel test
 
      }
`

## Final Assignment/Challenge

Here's the code:

`

     /*Modified for the last bit of homework for 2 June 2016:
      * 
      * Forward for 2 seconds
      * Left for half a second
      * Reverse for two second
      * Right for half
      * Forward for one second
      * ~ do this at any speed that you wish
      * 
      * Using Arduino to control an H-bridge and two motors
      * 
      * This program corresponds to the schematic here:
      * http://teachmetomake.com/wordpress/arduino-tutorial-h-bridge#Controlling_the_H-bridge_from_an_Arduino
      */
 
      // Control pins for the left half of the H-bridge
      // The "const" keyword prevents these variables from changing
      const int enable1 = 6; // PWM pin for speed control
      const int in1 = 4;
      const int in2 = 2;

      // Control pins for the right half of the H-bridge
      // The "const" keyword prevents these variables from changing
      const int enable2 = 9; // PWM pin for speed control
      const int in3 = 8;
      const int in4 = 7;
 
      void setup () {
         pinMode( enable1, OUTPUT);
         pinMode( in1, OUTPUT);
         pinMode( in2, OUTPUT);
         pinMode( enable2, OUTPUT);
         pinMode( in3, OUTPUT);
         pinMode( in4, OUTPUT);
         Serial.begin(9600);
      }

      void loop () {
 
         Serial.println("Move forward for 2 seconds"); //both motors go forward to start for 2 seconds
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         digitalWrite (enable1, HIGH);
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, HIGH); 
         delay (2000); // wait for humans to enjoy the bot going forward

         Serial.println("Stop for a moment");
         digitalWrite (enable1, LOW);
         digitalWrite (enable2, LOW);
         delay (100); 

         Serial.println("Turning left for .5 seconds");
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         analogWrite (enable1, 128); 
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, HIGH);
         delay (500); // wait for humans to enjoy the bot turning left for .5 seconds

         Serial.println("Stop for a moment");
         digitalWrite (enable1, LOW);
         digitalWrite (enable2, LOW);
         delay (100); 

         Serial.print("Reverse for 2 seconds");
         digitalWrite (in2, HIGH);
         digitalWrite (in1, LOW);
         digitalWrite (enable1, HIGH);
         digitalWrite (in4, HIGH);
         digitalWrite (in3, LOW);
         digitalWrite (enable2, HIGH); 
         delay (2000); // wait for humans to enjoy the bot going in reverse

         Serial.println("Stop for a moment");
         digitalWrite (enable1, LOW);
         digitalWrite (enable2, LOW);
         delay (100); 

         Serial.println("Turning right for .5 seconds");
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         digitalWrite (enable1, HIGH);
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         analogWrite (enable2, 128); 
         delay (500); // wait for humans to enjoy the bot turning right for .5 seconds

         Serial.println("Stop for a moment");
         digitalWrite (enable1, LOW);
         digitalWrite (enable2, LOW);
         delay (100); 

         Serial.println("Move forward for 1 second"); //both motors go forward for 1 second
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         digitalWrite (enable1, HIGH);
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, HIGH); 
         delay (1000); // wait for humans to enjoy the bot going forward

         Serial.println("Stop for a moment");
         digitalWrite (enable1, LOW);
         digitalWrite (enable2, LOW);
         delay (100); 
         // end of sequence
   
      }
`

Well, it works.  I don't know how well, it goes, or if it does what I want it to, but it moves.

### Things I learned
1. Check your Code! 
2. Check your Code! Again!

### Questions About Arduino or Multimeters
1. Can somebody please elucidate on how many arguments a function takes, what order they go in, and where I can find that information for different functions?
2. Which multimeter (if any) do you favor? Why?

### 2 Things I'd like to know more about
1. Alternate battery sources for the motors/rechargeable batteries
2. Wire color-coding conventions in electronics, beyond red = power and black = ground