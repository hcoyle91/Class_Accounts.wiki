# **Description:**
For this small project, my goal was to control the speed of a motor using a potentiometer. My final project showed that when I turned the  potentiometer towards the right, the motor spun faster. And when I spun the potentiometer to the left, the motor spun far slower.

 # **Wiring/Video**
![vid](https://www.youtube.com/watch?v=CYTWTmqcXOA)
[Motor Video](https://www.youtube.com/watch?v=CYTWTmqcXOA)
# **Code:**

int potPin = 0;

int motorPin = 5;

int speed;

int potVal;

 
void setup() {

    Serial.begin(9600);

    pinMode(potPin, INPUT);

    pinMode(motorPin, OUTPUT);

    

}

 

void loop() {

    speed = analogRead(potPin);

    potVal = map(speed, 0, 1023, 0, 255);

    analogWrite(motorPin, potVal);

    Serial.println(potVal); 

}                                          

# **Reflection**

Controlling the motor was challenging. The wiring tripped me up. I didn't understand the diode when I started to wire which led to me doing it wrong. After help from the teacher and some research the project was complete. 
