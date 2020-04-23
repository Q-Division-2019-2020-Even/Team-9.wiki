# Program for Arduino.

#include <Servo.h> 

int i; 

int n=15;

int ledPin = 8;                               //LED to indicate completion of winding

int servoPin = 5;                            //Pin for servo motor

int motorPin1 = 3;                           //Pin for DC motor

int motorPin2 = 4;                           //Pin for DC motor

 
Servo Servo;                                 // Create a servo object

void setup()

{

      pinMode(ledPin, OUTPUT);
      
      pinMode(motorPin1, OUTPUT);

      pinMode(motorPin2, OUTPUT);

      Serial.begin(9600);

}

void loop()

{ 
    
      Servo.attach(servoPin);                  //We need to attach the servo to the used pin number
  
      digitalWrite(motorPin1, HIGH);           //Starting the DC motor with maximum speed in clockwise direction by which winding starts

      digitalWrite(motorPin2, LOW);      
  
      for (i =0; i <= 15; i++)

      {

            Servo.write(0);                          //Linear motion of thread

            Servo.write(90);                         //Servo motor goes from 0 degree to 90 degrees and then back to 0 degree (to and fro motion) 

            Servo.write(0); 

      }

      Servo.detach();                          //Stop servo motor which stops linear motion
   
      digitalWrite(motorPin1, LOW);            //Stop dc motor which stops winding

      digitalWrite(motorPin2, LOW);
    
      digitalWrite(ledPin, HIGH);             //Turn the LED on to indicate the completion of winding(HIGH is the voltage level)

      delay(2000);                             //Wait for 2 second

      digitalWrite(ledPin, LOW);              //Turn the LED off by making the voltage LOW   

}