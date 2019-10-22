# **Description:**
For this tiny project I made an LED blink. It helped me remember coding from last year.



# **Code:**

int led = 9;         

int brightness = 0;  

int fadeAmount = 5;   
 



void setup() {

  Serial.begin(9600);

  pinMode(led, OUTPUT);

}




void loop() {



  analogWrite(led, brightness);



  

 



 brightness = brightness + fadeAmount;




  if (brightness <= 0 || brightness >= 255) {

    fadeAmount = -fadeAmount;

  



  }
 
  delay(50);

   Serial.println(brightness);

}

# **Reflection:**
This project was challenging due to me being rusty. But after I remembered stuff from last year it went smoothly.
