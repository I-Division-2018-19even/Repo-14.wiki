 
# **Sprint 1**
***

## x-axis 
***

### **materials used in the fabrication**

1. aluminium rods 6mm
2. wood planks 7cm X 9cm
3. wood planks 8cm X 9cm
4. nylon rod 14mm
5. NEMA 17 stepper motor
6. motor clamps
7. nuts and bolts
8. nails
9. 1/2 inch clamps
10. foam sheet for the slider

## **interaction aspect details**
***

### Energy interaction details
* The stepper motor had to be given 12v supply from the motor driver.
* The servo required 5v power supply from the Arduino.

### Data interaction
* the motor is given specific set of instructions from arduino.ide software through arduino mega board 

## **code**
***

#include<Servo.h>

Servo myservo;

const int stepPina = 2;

const int dirPina = 4;

const int stepPinb = 10;

const int dirPinb = 11;

int pos=0;
 

void setup () {

// Define os dois pinos como Saídas

myservo.attach(13);

pinMode (stepPina, OUTPUT);

pinMode (dirPina, OUTPUT);

pinMode (stepPinb, OUTPUT);

pinMode (dirPinb, OUTPUT);

}     

void loop() {

// permite que o motor se mova em uma direção particular

pinMode (stepPina, OUTPUT);

pinMode (stepPinb, OUTPUT);

for (pos = 180; pos >=40; pos = 1) { // goes from 180 degrees to 0 degrees

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15); }

  {

  for(int y = 0; y < 1; y++)

  {

   digitalWrite(dirPina, HIGH);
   
    for(int x = 0; x < 800; x++)

     {

      digitalWrite(stepPina,HIGH);

      delayMicroseconds(50);

      digitalWrite(stepPina,LOW);

      delayMicroseconds(50);

      delay(10);


     }

}

     digitalWrite(dirPinb, HIGH);

{ 

     for(int x = 0; x < 500; x++)

     {

      digitalWrite(stepPinb,HIGH);

      delayMicroseconds(50);

      digitalWrite(stepPinb,LOW);

      delayMicroseconds(50);

      delay(10);

      }

}

digitalWrite(dirPina, LOW);

   {

    for(int x = 0; x < 800; x++)

     {

      digitalWrite(stepPina,HIGH);

      delayMicroseconds(50);

      digitalWrite(stepPina,LOW);

      delayMicroseconds(50);

      delay(10);

     }
}

 digitalWrite(dirPinb, LOW);

{ 

     for(int x = 0; x < 500; x++)

     {

      digitalWrite(stepPinb,HIGH);

      delayMicroseconds(50);

      digitalWrite(stepPinb,LOW);

      delayMicroseconds(50);

      delay(10);

      }
      
}

for (pos = 40; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees

    // in steps of 1 degree

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position
  }

} 
exit(0);
}





      
      

 