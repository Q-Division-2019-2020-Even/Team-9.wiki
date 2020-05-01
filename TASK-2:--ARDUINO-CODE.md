# Program for Arduino.

#include <Servo.h> 

int i; 

int n=15;

int ledPin = 13;                                       //LED to indicate completion of winding

int servoPin = 9;                                      //Pin for servo motor

int motorPin1 = 11;                                    //Pin for DC motor

int motorPin2 = 12;                                    //Pin for DC motor

 
Servo servo;                                 // Create a servo object

void setup()

{

      pinMode(ledPin, OUTPUT);
      
      pinMode(motorPin1,OUTPUT);

      pinMode(motorPin2,OUTPUT);

      Serial.begin(9600);

}

void loop()

{ 
    
      Servo.attach(servoPin);                  //We need to attach the servo to the used pin number
  
      digitalWrite(motorPin1, HIGH);           //Starting the DC motor with maximum speed in clockwise direction by which winding starts

      digitalWrite(motorPin2, LOW);      
  
      for (i =0; i <= n; i++)

      {

            Servo.write(0);                          //Linear motion of thread

            Servo.write(120);                         //Servo motor goes from 0 degree to 120 degrees and then back to 0 degree (to and fro motion) 

            delay(1500);                             //Wait for 1.5seconds

            Servo.write(0); 
 
            delay(1500);                            //Wait for 1.5seconds
      }

      Servo.detach();                          //Stop servo motor which stops linear motion
   
      digitalWrite(motorPin1, LOW);            //Stop dc motor which stops winding

      digitalWrite(motorPin2, LOW);
    
      digitalWrite(ledPin, HIGH);             //Turn the LED on to indicate the completion of winding(HIGH is the voltage level)

      delay(5000);                             //Wait for 5 second

      digitalWrite(ledPin, LOW);              //Turn the LED off by making the voltage LOW   

}