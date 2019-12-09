# Movements unit

## Circuit Diagram
![](https://github.com/G-division-2019-2020-odd/Repo-04/blob/master/Screenshot%20(60).png)



## Flow chart 
![](https://github.com/G-division-2019-2020-odd/Repo-04/blob/master/flowchart3.png)



## Base
![](https://github.com/G-division-2019-2020-odd/Repo-04/blob/master/Screenshot%20(14).png)

## Holding rods
![](https://github.com/G-division-2019-2020-odd/Repo-04/blob/master/Screenshot%20(16).png)

## Final assembly  
![](https://github.com/G-division-2019-2020-odd/Repo-04/blob/master/Screenshot%20(15).png)



## Bill Of Materials


| Sl.No | Part Name | Materials With Which Part Is Made | Description Of The Part | Quantity Required| Fabrication Process|
|-------|-----------|-----------------------------------|-------------------------|------------------|--------------------|
|1.|PVC Pipe| |300mm,Medium strength| |-|
|2.|Base|Acrylic sheet|22cm * 17cm * 4mm|1|Drilling|
|3.|Base|foam sheet|20cm * 20cm * 4mm|1|Drilling|
|4.|C-Clamp|Aluminium|20cm*5cm|2|Drilling|
|5.|L-Clamp|Steel alloy|Tough| |Bending|
|6.|Bolts|Steel alloy|d=4mm,75mm| |-|
|7.|Nuts|Steel alloy|d=4mm| |-|
|8.|Bolts|Steel alloy|d=5mm,75mm| |-|
|9.|Motor Clamp|Steel alloy|-| |-|

# A)Building Phase
## Subsystem Name:
Sensing and Indication unit
## Fabrication Plan:
Distance Sensor is placed between two circular disks so that the wrapping stops if someone interrupts the process. Two push buttons are used to switch between the rolls. Another push button to start and stop the process. LCD to display and to indicate all the aspects of the machine.
## Program:
#include <LiquidCrystal.h>

#include <Servo.h>  // add servo library
#define sw1_pin 2
#define sw2_pin 3

Servo myservo;  // create servo object to control a servo

int trigPin=7;
int echoPin=6;

int inputVal = 0;


volatile boolean sw1 = false;
volatile boolean sw2 = false;
uint8_t sw1ButtonState = 0;
uint8_t sw2ButtonState = 0;
uint8_t lastsw1ButtonState = 0;
uint8_t lastsw2ButtonState = 0;
const int rs = A0, en = A1, d4 = A2, d5 = A3, d6 = A4, d7 = A5;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

long duration,distance;

void setup() {
  Serial.begin(9600);
  
  pinMode(sw1_pin, INPUT_PULLUP);
  pinMode(sw2_pin, INPUT_PULLUP);
  pinMode(10,OUTPUT);        //motor off
   pinMode(trigPin, OUTPUT);         // set trig pin as output
  pinMode(echoPin, INPUT);          //set echo pin as input to capture reflected 
  myservo.attach(8);  // attaches the servo on pin 9 to the servo object
  lcd.begin(16, 2);
  // Print a message to the LCD.
  
}

void loop() {
     digitalWrite(trigPin, LOW);
  delayMicroseconds(2);   
  digitalWrite(trigPin, HIGH);     // send waves for 10 us
  delayMicroseconds(10);
  duration = pulseIn(echoPin, HIGH); // receive reflected waves
  distance = duration / 58.2;   // convert to distance
  delay(10); 
 
     checkIfSw1ButtonIsPressed();
     checkIfSw2ButtonIsPressed();
     if (distance < 18)
   {
    lcd.setCursor(0,0);
    lcd.print("Caution!!!!          ");
    lcd.setCursor(0,1);
    lcd.print("Remove your Hand      ");
    digitalWrite(10, HIGH); 
   }
  else if (distance > 18)
  
  {
  
 
     if( sw1){
      Serial.println("sw1");
       sw1 = false;
       myservo.write(20);
       delay(15);
       lcd.setCursor(0, 0);
       lcd.print("Wrapp changed to");
        lcd.setCursor(0, 1);
  // print the number of seconds since reset:
  lcd.print("Wrapp 1                  ");
    digitalWrite(10, LOW);
     }
     else if( sw2){
      Serial.println("sw2");
       sw2 = false;
       myservo.write(170);
       delay(15);
       lcd.setCursor(0, 0);
       lcd.print("Wrapp changed to");
        lcd.setCursor(0, 1);
  // print the number of seconds since reset:
  lcd.print("Wrapp 2                  ");
    digitalWrite(10, LOW);
     }
  }

  }

                            












void checkIfSw1ButtonIsPressed()
{
    sw1ButtonState   = digitalRead(sw1_pin);
 
    if (sw1ButtonState != lastsw1ButtonState)
  {
    if ( sw1ButtonState == 0)
    {
      sw1=true;
    }
    delay(50);
  }
   lastsw1ButtonState = sw1ButtonState;
 }

void checkIfSw2ButtonIsPressed()
{
    sw2ButtonState   = digitalRead(sw2_pin);
 
    if (sw2ButtonState != lastsw2ButtonState)
  {
    if ( sw2ButtonState == 0)
    {
      sw2=true;
    }
    delay(50);
  }
   lastsw2ButtonState = sw2ButtonState;
 }
# B)Testing Phase
## Functionality Test Results:
Distance sensors works perfectly as well as the buttons. LCD displays if we are using wrap 1 or wrap 2. As well as it indicates to remove your hand if someone interrupts during the process.
## Integration Test Result:
Both distance sensor and LCD display works perfectly along with Dc and servo motor.
## Performance Test Result:
Sensing and Indication units are working.
# Built Image
![](https://github.com/G-division-2019-2020-odd/Repo-04/blob/master/wrapping%20machine.jpg)

