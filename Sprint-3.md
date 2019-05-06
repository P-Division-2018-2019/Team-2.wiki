# Subsystem:
  Drilling

# Fabrication: 
  Rack and pinion mechanism mounted on chassis.

# Interaction details: 
The rack and pinion mechanism is installed for the purpose of drilling. There is a servo motor(FATUBA S3003)connected which rotates the pinion. This converts rotational motion into linear motion. Thus the drill can move up and down. There is a dc motor(1000 rpm) connected to drill bit which serves the purpose of drilling.
There is an app built which has commands:
Drill up,
Drill down,
Rotate.

# code
### dc motor to drill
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

  }
### rack and pinion operating servo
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

  }
