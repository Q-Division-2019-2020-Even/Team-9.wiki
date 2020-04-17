# Program for Arduino.

#include <Servo.h> 

int i;
 
int n=15;
 
Servo S;


void setup()

{ 

  pinMode(8, OUTPUT);

  pinMode(9, OUTPUT);
 
}

void loop()

{ 
    
   S.attach(5);
                  
   digitalWrite(8, HIGH);

   delay(2000);

   digitalWrite(8, LOW);


   digitalWrite(3, HIGH);

   digitalWrite(4, LOW);
      
  
   for (i =0; i <= 15; i++)

   {
   S.write(0);
 
   S.write(90);
 
   S.write(0);
 
   }

   S.detach();
 
   
   digitalWrite(3, LOW);

   digitalWrite(4, LOW);


    
   digitalWrite(9, HIGH);

   delay(2000);

   digitalWrite(9, LOW);

   
   
   digitalWrite(6, LOW);

   digitalWrite(7, HIGH);

   delay(4*1000);


   
   digitalWrite(6, LOW);
 
   digitalWrite(7, LOW);


   
   digitalWrite(3, HIGH);

   digitalWrite(4, LOW); 
 
   delay(1000);


   
   digitalWrite(3, LOW);

   digitalWrite(4, LOW); 


  
   digitalWrite(6, HIGH);

   digitalWrite(7, LOW);

   delay(4*1000);


   
   digitalWrite(6, LOW); 

   digitalWrite(7, LOW); 
         
   delay(1000*60);

}