# Lab-3-TEC-284
// Branching 

    pinMode(A6, INPUT);
    int lightLevel = analogRead(A6);
    Serial.begin(9600);
    Serial.println(lightLevel);

    if (lightLevel > 100) 
    {
      digitalWrite(4, LOW);
      delay (100);
    }

    if (lightLevel < 100) 
    {
      digitalWrite(4, HIGH);
    }
}

    


void loop() {
  // put your main code here, to run repeatedly:
}
