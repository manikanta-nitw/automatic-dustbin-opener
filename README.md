# A touchless lid in three movements

![Arduino lid moves from zero to ninety degrees and closes after two seconds](./docs/lid-cycle.svg)

The HC-SR04 measures the echo time. An Arduino Uno calculates distance and drives the SG90 servo. The sketch accepts readings **above zero and below 15 cm**. At exactly 15 cm, the lid stays closed.

| Connection | Uno pin |
|---|---|
| HC-SR04 trigger | D9 |
| HC-SR04 echo | D10 |
| SG90 control | D6 |

## Circuit Diagram

![Automatic Dustbin Opener Circuit Diagram](./Screenshot%202025-12-19%20002131.png)

## Arduino code

```cpp
#include <Servo.h>

Servo dustbinServo;

int trigPin = 9;
int echoPin = 10;
long duration;
int distance;

void setup() {
  dustbinServo.attach(6);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  dustbinServo.write(0);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;

  if (distance > 0 && distance < 15) {
    dustbinServo.write(90);
    delay(2000);
    dustbinServo.write(0);
  }
}

```

**A useful edge case** · After the two-second delay the sketch closes the lid, then takes another measurement. Holding an object in range can start a second cycle.

<details><summary>Parts and wiring</summary>

## Components used

Arduino UNO

Ultrasonic Sensor (HC-SR04)

Servo Motor (SG90)

Breadboard

Jumper Wires

Power Supply (USB / 9V Battery)

Dustbin

## Circuit connections

Ultrasonic Sensor Connections:

VCC → 5V

GND → GND

TRIG → Digital Pin 9

ECHO → Digital Pin 10

Servo Motor Connections:

Red wire → 5V

Brown/Black wire → GND

Yellow wire → Digital Pin 6

</details>

## Prototype observations

The sensor triggered the lid without contact. The mechanism needs a stable supply and protection from outdoor conditions. Repeated operation also introduces hinge and servo wear.

## References

Arduino Official Documentation

HC-SR04 Ultrasonic Sensor Datasheet

Servo Motor Datasheet

Electronics Tutorials

Embedded Systems Books

---

[Manikanta Mommileti](https://github.com/manikanta-nitw) · [Project directory](https://github.com/manikanta-nitw#project-directory)
