# **Sprint 2**
***
# Y-plotter and dropping unit 
***

## materials required for fabircation
1. aluminium rod 6mm
2. nylon rod 14mm 
3. wood planks 9cm X 7cm
4. wood planks 9cm X 8cm
5. 1/2 inch clamps
6. nuts and bolts
9. Dropping unit
10. servo motor
11. stepper motor
12. motor clamps


## interaction details
***
### Energy interaction
* The stepper motor was supplied with 12V power from the motor driver
* the motor driver was supplied with 12V power. 

### Data interaction
* The stepper motor was sent data from Arduino about the required movement and to control.
* The input was given from MIT app we have built.

## code
***
int a=4; int b=5; int c=6; int d=7;

#include<Servo.h> Servo myservo; int pos=0;

void setup() { pinMode(a, OUTPUT);

pinMode(b, OUTPUT);

pinMode(c, OUTPUT);

pinMode(d, OUTPUT);

myservo.attach(3); }

void loop()

{

for (pos = 90; pos >= 0; pos -= 1)

{

 myservo.write(pos);            
delay(5); 
}

digitalWrite(a,LOW);

digitalWrite(b, LOW);

digitalWrite(c, LOW);

digitalWrite(d, HIGH);

delay(5);

digitalWrite(a, LOW);

digitalWrite(b, LOW);

digitalWrite(c, HIGH);

digitalWrite(d, LOW);

delay(5);

digitalWrite(a, LOW);

digitalWrite(b, HIGH);

digitalWrite(c, LOW);

digitalWrite(d, LOW);

delay(5);

digitalWrite(a, HIGH);

digitalWrite(b, LOW);

digitalWrite(c, LOW);

digitalWrite(d, LOW);

delay(5);

for (pos = 0; pos <= 90; pos += 1)

{

myservo.write(pos);             
delay(15);                      
}

}



image of sprint 2

![](https://user-images.githubusercontent.com/46932559/57210437-41ebf280-6ffa-11e9-9e5b-686303371500.jpeg)

## Functionality Test

![](https://user-images.githubusercontent.com/46932559/57211368-a3619080-6ffd-11e9-92e9-d141267bc90e.png)


