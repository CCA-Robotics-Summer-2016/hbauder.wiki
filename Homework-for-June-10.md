So, better late than never.

I kinda got the code working, but I had a few problems.

1st, I couldn't get it to stop turning in circles, and I didn't think it was because of the code.  I checked my wiring, and, sure enough, I had one of the motors wired up backwards.  

2nd, I couldn't get it to recognize distances, it just kept returning "invalid values; heading into the unknown".  I double checked that my code was the same as in the example test code that we used to verify that the sensor actually worked.  It was, and then I wanted to test the sensor to make sure that it worked, even though I'd done that already, so I re-loaded the test code.  The sensor worked just fine with the test code, so I knew the sensor wasn't broken.  

I used some of the code that we worked on in class, and added some more of my own modifications.

I think that the main problem with getting my bot to recognize things in front of it is twofold: first, that the sensor is on the front of the box; and second, and most significant, my bot box only has two wheels, so the sensor, being placed where it is on the front of the box, is pointed up in the air, rather than forward, so it doesn't have any way to actually register anything accurately.  

So, the moral of that story is, I need to put some braces underneath my bot so it sits level all the time.  I'll be doing that over the weekend.

I shall update this afterwards, so we will know if that modification does the trick or not!

Here is the code I used:

`

     /*
     *Heather's code for the ultrasonic distance-sensing robot that avoids obstacles
     */

       //Control Pins for the left half of H-bridge
      const int enable1 = 6; // PWM pin for speed control
      const int in1 = 4;
      const int in2 = 2;
      // Control pins for the right half of the H-bridge
      const int enable2 = 9; // PWM pin for speed control
      const int in3 = 8;
      const int in4 = 7;
      //Control pins for ultrasonic sensor
      const int trigPin = 13;
      const int echoPin = 11;


      void setup() {

        //control pins for ultrasonic sensor
        pinMode(trigPin, OUTPUT);
        pinMode(echoPin, INPUT);
        //control pins for the left motor
        pinMode( enable1, OUTPUT);
        pinMode( in1, OUTPUT);
        pinMode( in2, OUTPUT);
        //control pins for the right motor
        pinMode( enable2, OUTPUT);
        pinMode( in3, OUTPUT);
        pinMode( in4, OUTPUT);

        Serial.begin(9600);

      }

      void loop() {

       long distance;
        distance = measureDistance ();
        Serial.print (distance);
        Serial.println ("cm");
  
       if (distance >= 200 || distance <= 0) {
          Serial.println("invalid values; heading into the unknown");
          goForward (500);
          stopRobot (100);
       }
  
       else if (distance < 20) {
         Serial.println ("Too Close; Back up and turn");
         stopRobot (100);
         goReverse (500);
         turnRight (250);    
       }
  
       else if (distance >= 20 || distance < 200) {
         Serial.println ("distance in acceptable range");
         goForward (500);
         stopRobot (100);
         }
  
        else {
          Serial.println ("heading into the unknown");
          goForward (500);
          stopRobot (100);
         }
  
      }

      void goForward (int timeToMove) {
        //Go Forward fora certain abmount of time
        Serial.print ("Move forward for ");
        Serial.println (timeToMove); //both motors go forward
        digitalWrite (in1, HIGH);
        digitalWrite (in2, LOW);
        digitalWrite (enable1, HIGH);
        digitalWrite (in3, HIGH);
        digitalWrite (in4, LOW);
        digitalWrite (enable2, HIGH);
        delay (timeToMove); // wait for humans to enjoy the bot going forward
      }

     void turnLeft (int timeToMove) {
        Serial.print ("turn left for ");
        Serial.println (timeToMove);
        digitalWrite (in1, HIGH);
        digitalWrite (in2, LOW);
        analogWrite (enable1, 200);
        digitalWrite (in3, HIGH);
        digitalWrite (in4, LOW);
        analogWrite (enable2, 150);
        delay (timeToMove);
      }

     void turnRight (int timeToMove) {
       Serial.print ("turn right for ");
       Serial.println (timeToMove);
       digitalWrite (in1, HIGH);
       digitalWrite (in2, LOW);
       analogWrite (enable1, 150);
       digitalWrite (in3, HIGH);
       digitalWrite (in4, LOW);
       analogWrite (enable2, 200);
       delay (timeToMove);
     }

      void stopRobot (int timeToMove) {
        Serial.print ("stop for ");
        Serial.println (timeToMove); //both motors stop
        digitalWrite (in1, LOW);
        digitalWrite (in2, LOW);
        digitalWrite (enable1, LOW);
        digitalWrite (in3, LOW);
        digitalWrite (in4, LOW);
        digitalWrite (enable2, LOW);
        delay (timeToMove); // wait for humans to enjoy the bot stopping
      }

       void goReverse (int timeToMove) {
         //Go backward for a certain abmount of time
        Serial.print ("Move backwards for ");
        Serial.println (timeToMove); //both motors go in reverse
        digitalWrite (in1, LOW);
        digitalWrite (in2, HIGH);
        digitalWrite (enable1, HIGH);
        digitalWrite (in3, LOW);
        digitalWrite (in4, HIGH);
        digitalWrite (enable2, HIGH);
        delay (timeToMove); // wait for humans to enjoy the bot going in reverse
      }

      long measureDistance () {
       long duration, distance;

       // send the pulse
       digitalWrite(trigPin, LOW); 
       delayMicroseconds(2); // low for 2 microseconds
       digitalWrite(trigPin, HIGH);
       delayMicroseconds(10); // high for 10 microseconds
       digitalWrite(trigPin, LOW);
       duration = pulseIn(echoPin, HIGH); // measure the time to the echo
       distance = (duration/2) / 29.1;  // calculate the distance in cm
       return distance;
     }

`

After seeing the edits that Michael posted,  I have since modified my code.
Here is the new code:

`


     /*
       Heather's code for the ultrasonic distance-sensing robot that avoids obstacles
       modificaions based on M. Shiloh's modifications to Abrar's original code
     */

     //Control Pins for the left half of H-bridge
     const int enable1 = 6; // PWM pin for speed control
     const int in1 = 4;
     const int in2 = 2;
     // Control pins for the right half of the H-bridge
     const int enable2 = 9; // PWM pin for speed control
     const int in3 = 8;
     const int in4 = 7;
     //Control pins for ultrasonic distance sensor
     const int trigPin = 13;
     const int echoPin = 11;


     void setup() {

       //control pins for ultrasonic sensor
       pinMode(trigPin, OUTPUT);
       pinMode(echoPin, INPUT);

       //control pins for the left motor
       pinMode( enable1, OUTPUT);
       pinMode( in1, OUTPUT);
       pinMode( in2, OUTPUT);

       //control pins for the right motor
       pinMode( enable2, OUTPUT);
       pinMode( in3, OUTPUT);
       pinMode( in4, OUTPUT);

       Serial.begin(9600);

     }

     void loop() {

       long distance;
       distance = measureDistance ();
       Serial.print (distance);
       Serial.println ("cm");

       // check validity of distance
       if (distance >= 200 || distance <= 0) {
         Serial.println("invalid values; heading into the unknown");
         goForward (100);
       }

       else  {
         if (distance < 20) {
           //turn left, take measurement
           //turn right, take measurement
           //go towards greater distance

           turnLeft (100);
           int leftDistance = measureDistance();
           turnRight (200);
           int rightDistance = measureDistance();
           turnLeft (100); //return to forward position

           if (leftDistance >= 200
               || leftDistance <= 0
               || rightDistance >= 200
               || rightDistance <= 0)
           {
             Serial.println ("Either Left or Right reading is bad");

           }
           else if (leftDistance > rightDistance) {
             turnLeft (100);
           }
           else {
             turnRight (100);
           }
         } //end of case for distance less than 20
 
         //begin case for valid range with distance greater than 20
         else  {
           Serial.println ("distance in acceptable range");
           goForward (500);
         }
       } //end valid range case
     } //end loop

     //The section that follows is used to define the functions used in this code loop

       void goForward (int timeToMove) {
         //Go Forward fora certain abmount of time
         Serial.print ("Move forward for ");
         Serial.println (timeToMove); //both motors go forward
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         digitalWrite (enable1, HIGH);
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, HIGH);
         delay (timeToMove); // wait for humans to enjoy the bot going forward
       }

       void turnLeft (int timeToMove) {
         Serial.print ("turn left for ");
         Serial.println (timeToMove);
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         analogWrite (enable1, 200);
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         analogWrite (enable2, 150);
         delay (timeToMove);
       }

       void turnRight (int timeToMove) {
         Serial.print ("turn right for ");
         Serial.println (timeToMove);
         digitalWrite (in1, HIGH);
         digitalWrite (in2, LOW);
         analogWrite (enable1, 150);
         digitalWrite (in3, HIGH);
         digitalWrite (in4, LOW);
         analogWrite (enable2, 200);
         delay (timeToMove);
       }

       void stopRobot (int timeToMove) {
         Serial.print ("stop for ");
         Serial.println (timeToMove); //both motors stop
         digitalWrite (in1, LOW);
         digitalWrite (in2, LOW);
         digitalWrite (enable1, LOW);
         digitalWrite (in3, LOW);
         digitalWrite (in4, LOW);
         digitalWrite (enable2, LOW);
         delay (timeToMove); // wait for humans to enjoy the bot stopping
       }

       void goReverse (int timeToMove) {
         //Go backward for a certain abmount of time
         Serial.print ("Move backwards for ");
         Serial.println (timeToMove); //both motors go in reverse
         digitalWrite (in1, LOW);
         digitalWrite (in2, HIGH);
         digitalWrite (enable1, HIGH);
         digitalWrite (in3, LOW);
         digitalWrite (in4, HIGH);
         digitalWrite (enable2, HIGH);
         delay (timeToMove); // wait for humans to enjoy the bot going in reverse
       }

       long measureDistance () {
         long duration, distance;

         // send the pulse
         digitalWrite(trigPin, LOW);
         delayMicroseconds(2); // low for 2 microseconds
         digitalWrite(trigPin, HIGH);
         delayMicroseconds(10); // high for 10 microseconds
         digitalWrite(trigPin, LOW);
         duration = pulseIn(echoPin, HIGH); // measure the time to the echo
         distance = (duration / 2) / 29.1; // calculate the distance in cm
         return distance;
       }

`