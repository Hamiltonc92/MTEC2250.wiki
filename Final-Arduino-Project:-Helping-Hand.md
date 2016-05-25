**Summary:**
For my final project, i decided to make a muscle sensor as part of the my "Helping Hand" idea. I first needed to indicate that the muscle sensor could properly detect if you are experiencing muscle tension. So i acquired the materials needed to build a muscle sensor and made a code that would properly show how much tension is being used.

**Components Used:**
- Myoware Sesnsor

- Jumper Wires

- Arduino Uno

- LED & Resistor

- Breadboard

- Solder

- Male Pin Header

**Issues:**
My only issue was making the code that would properly detect muscle tension in your arm. The reason this was so hard was because all the code online was for the muscle sensor but for that specific use not my specific. So i had to read about the muscle sensor online and try to pick and pull pieces of code together to come up with the code i have now.

**Arduino Code:**
`const int iSensorPin = A3;`
`const int iMinThreshVal = 350;`
`int LED (9);`

`void setup() {`
  `pinMode(LED,OUTPUT);`
  `Serial.begin(9600);`
`}`

`// the loop routine runs over and over again forever:`
`void loop() {`
  `// read the input on analog pin 0:`
  `int sensorValue = analogRead(A3);`
  `// Convert the analog reading (which goes from 0 - 1023) to a voltage (0 - 5V):`
  `float voltage = sensorValue * (5.0 / 1023.0);`
  `// print out the value you read:`
  `Serial.println(voltage);`
 `int iSensorVal = analogRead(iSensorPin);`


  `if(iSensorVal < iMinThreshVal)        `
  `{ `
    `digitalWrite(LED, HIGH);`
  `}`
  
  `else `
  `{ `
     `digitalWrite(LED, LOW); `
  `} `
  
`}`




**Pictures:**


