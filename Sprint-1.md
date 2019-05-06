 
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

const int stepPinb = 10;
const int dirPinb = 11;
int pos=0;
 
void setup () {
// Define os dois pinos como Saídas


pinMode (stepPinb, OUTPUT);
pinMode (dirPinb, OUTPUT);
}     
void loop() {

pinMode (stepPinb, OUTPUT);
  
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
exit(0);}






      
            

 