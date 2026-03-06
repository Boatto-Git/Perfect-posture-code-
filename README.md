# Perfect-posture-code-
# Perfect-posture-code-
#include <Adafruit_CircuitPlayground.h>

#define sensorPin A0

int sensorValue;

// adjust these after checking Serial Monitor
int greenThreshold = 910;
int yellowThreshold = 1000;

void setup() {
  Serial.begin(9600);
  CircuitPlayground.begin();
  CircuitPlayground.speaker.enable(true);
}

void loop() {

  sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);

  // GREEN (no pressure)
  if (sensorValue < greenThreshold) {

    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 0, 255, 0);
    }

    delay(50);
  }

  // YELLOW (medium pressure)
  else if (sensorValue < yellowThreshold) {

    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 255, 0);
    }

    CircuitPlayground.playTone(600, 120);
    delay(350);   // slower warning beep
  }

  // RED (high pressure)
  else {

    for (int i = 0; i < 10; i++) {
      CircuitPlayground.setPixelColor(i, 255, 0, 0);
    }

    CircuitPlayground.playTone(1200, 120);
    delay(120);   // fast alarm beeping
  }

}
