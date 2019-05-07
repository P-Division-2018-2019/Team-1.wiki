# Subsystem Name - Locomotion
### Building phase:
#### To build this subsystem ,we were used an chassy ,2 dc motors, 1 two channel relay, 4 wheels , arduino and connecting wires.
### Fabrication process:
#### A metallic base (chassy) of 17*27 dimension was taken ,to which the holes of particular dimension was drilled at particular place,through which nuts and  bolts were fixed .Nuts and bolts were fixed with motor clamps to hold dc motor .we have attached 4 fiber wheels(r1=3.2 & r2= 3) to 2 dc motor respectively ,then connections were made.thus the sprint is completed.
### Interaction phase: 
#### There is an spatial interaction between locomotion system with loading,unloading and arm movement.There is a data interaction .we are controlled the locomotion through bluetooth module.
### Testing phase:
#### We tested the individual working of dc motor attached to chassy .we have first checked DC motor and arduino and made it run it.it worked successfully.
Thus we completed with sprint 1.
### Program:

int pin1=6;

int pin2=7;

int pin3=8;

int pin4=9;


void setup() {
 
  pinMode(pin1,OUTPUT);

  pinMode(pin2,OUTPUT);

  pinMode(pin3,OUTPUT);

  pinMode(pin4,OUTPUT);

  Serial.begin(9600);

}

void loop() {

 int data;

  if(data=1)

  {

 digitalWrite(pin1,HIGH);

 digitalWrite(pin2,LOW);

 digitalWrite(pin3,HIGH);

 digitalWrite(pin4,LOW);

 delay(1000);

  }

  else if(data=2)

  {

 digitalWrite(pin1,LOW);

 digitalWrite(pin2,HIGH);

 digitalWrite(pin3,LOW);

 digitalWrite(pin4,HIGH);

 delay(1000);

  }

  else if(data=3)

  {

  digitalWrite(pin1,HIGH);

 digitalWrite(pin2,LOW);

 digitalWrite(pin3,LOW);

 digitalWrite(pin4,LOW);

 delay(1000);

  }

  else if(data=4)

  {

 digitalWrite(pin1,LOW);


 digitalWrite(pin2,LOW);

 digitalWrite(pin3,HIGH);

 digitalWrite(pin4,LOW);

 delay(1000);

  }

  else if(data=5)

  {

 digitalWrite(pin1,LOW);

 digitalWrite(pin2,LOW);

 digitalWrite(pin3,LOW);

 digitalWrite(pin4,LOW);

 delay(1000);

}
## Built subsystem photo:
![IMG-20190507-WA0021](https://user-images.githubusercontent.com/46956239/57316007-705cf100-7112-11e9-92b9-0a7edf6738ef.jpg)

  
  


 
