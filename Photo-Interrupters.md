# **Description:**
For this small project, I made an LED light up when any object passed through my photointerupter. My final product only consisted of 1 photointerupter and 1 LED.

# **Pictures/Video:**

# **Code**


const byte ledPin = 13;

const byte interruptPin = 2;

volatile byte state = LOW;



void setup() {

  pinMode(ledPin, OUTPUT);

  pinMode(interruptPin, INPUT_PULLUP);

  attachInterrupt(digitalPinToInterrupt(interruptPin), blink, CHANGE);

}

void loop() {

  digitalWrite(ledPin, state);

Serial.println(state);



}



void blink() {

  state = !state;

}

# **Reflection:**
This project was simple. I had a few minor errors in my code and my wiring. But for the most part in went smoothly.



