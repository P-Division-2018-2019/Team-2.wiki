# Subsystem :
 Excavation

# Fabrication plan: 
arms are made with acrylic sheets

# Interaction aspect details:
A 15cm*3cm acrylic sheet of 3mm is cut and joined to 12cm*3cm acrylic sheet of 3mm. This forms one side of the arm. There are two such arm sides to form the arm. The end of 15*3cm arm is fixed  to chassis and the end of 12*3cm arm is connected to the scoop. The scoop is made with metal sheet . Its dimensions are 10cm*4cm*4cm. 
A servo motor(SG90 9g) is connected to scoop to move it up and down. Another servo motor(MG 995) is connected to the base of arm on chassis to move arm up and down. Power to servos are given by 5V power bank or battery

App is built which contains command like
Scoop up
Scoop down
Arm up
Arm down

# code
### scoop head operating servo
else if(blue=='b')
{
   Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(52,HIGH);
digitalWrite(53,LOW);
}
else if(blue=='c' )
{
   Serial.println("BLUE IS " );
  Serial.println(blue);
digitalWrite(52,LOW);
digitalWrite(53,LOW);
}
### arm operating servo
else if(blue=='5')
  {

     Serial.println("BLUE IS " );
  Serial.println(blue);
    
    if(pos1<=150)
    {    
    pos1 = pos1+10;
    myservo1.write(pos1);              // tell servo to go to position in variable 'pos'
    delay(15);
    } 
  }
  
  else if(blue=='6')
  {
     Serial.println("BLUE IS " );
  Serial.println(blue);
    if(pos1>=90)
    {
      pos1 = pos1-10;
      myservo1.write(pos1);              // tell servo to go to position in variable 'pos'
    delay(15);
     
  }// waits 15ms for the servo to reach the position
  }

  }

