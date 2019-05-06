# Subsystem name:
Locomotion

# Fabrication plan: 
chassis is bought and is fabricated with foam sheet to avoid short circuit

# Interaction aspect details:
Four wheels are fixed. Two wheels are connected with two dc motors(60 rpm each) with the help of two relays. This is connected to 12V adopter. The bluetooth and arduino are given connection. There is a app built which works on bluetooth. It has commands like 
### Move forward
### Move backward
### Move left
### Move right
###Stop

# Code:

void setup() {
  pinMode(5,OUTPUT);
 pinMode(6,OUTPUT); 
 pinMode(7,OUTPUT);
 pinMode(8,OUTPUT);
 pinMode(13,OUTPUT);
 Serial.begin(9600);
  }

void loop() {
  
char blue=Serial.read();
  
 
   if(blue=='0' )
  {

     Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(5,HIGH);
digitalWrite(6,LOW);
digitalWrite(7,HIGH);
digitalWrite(8,LOW);
}
else if(blue=='1' )
  {

     Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(5,LOW);
digitalWrite(6,HIGH);
digitalWrite(7,LOW);
digitalWrite(8,HIGH);
  }
else if(blue=='2' )
{

   Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(5,LOW);
digitalWrite(6,LOW);
digitalWrite(7,HIGH);
digitalWrite(8,LOW);
}
else if(blue=='3')
{

   Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(5,HIGH);
digitalWrite(6,LOW);
digitalWrite(7,LOW);
digitalWrite(8,LOW);
}
else if(blue=='4' )
{

   Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(5,LOW);
digitalWrite(6,LOW);
digitalWrite(7,LOW);
digitalWrite(8,LOW);
}
  }