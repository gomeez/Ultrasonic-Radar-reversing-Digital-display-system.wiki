//HC-SR04 Ultrasonic Distance Sensor with 7 Segment Display

#include <SevSeg.h>

#define TRIG_PIN A3
#define ECHO_PIN A4
#define RED_PIN 1 

SevSeg sevseg;

uint16_t duration = 0;
uint32_t interval = 0;
float distance = 0;

uint32_t interval2 = 200;
// Record the time of the last strobe
unsigned long previousMillis = 0;

void setup()
{
  uint8_t numDigits = 4;
  uint8_t digitPins[] = {2, 3, 4, 5};
  uint8_t segmentPins[] = {6, 7, 8, 9, 10, 11, 12, 13};
  uint8_t displayType = COMMON_ANODE; // (Common Anode or Common Cathode)

  bool resistorsOnSegments = false;
  bool updateWithDelays = false;
  bool leadingZeros = false;
  bool disableDecPoint = false;

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(RED_PIN, OUTPUT); 
  
  sevseg.begin(displayType, numDigits, digitPins, segmentPins, resistorsOnSegments,
               updateWithDelays, leadingZeros, disableDecPoint);
  sevseg.setBrightness(90);
}

void loop()
{
    if ((millis() - interval) >= 100) {
    interval = millis();

    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(5);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);

    // Read time of the trig and echo pins
    duration = pulseIn(ECHO_PIN, HIGH);

    // Calculates the distance
    distance = (duration / 2) / 34;

    sevseg.setNumber(distance);

  }

  sevseg.refreshDisplay();


    // If the distance is less than 10, the red light flashes
  
    if (distance < 20) {

  // Get the current time
    unsigned long currentMillis = millis();

    // Judge whether the time interval of strobe is up
    if (currentMillis - previousMillis >= interval2) {
    // Record the current time
    previousMillis = currentMillis;

    // Toggle the status of LED
    digitalWrite(RED_PIN, !digitalRead(RED_PIN));
    } 
    }else {
      digitalWrite(RED_PIN, LOW);
    }
}