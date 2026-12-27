## Arduino IR Sensor Projects & Interfacing Guide

This repository provides a practical guide to common IR sensor modules with Arduino Uno. It covers working principles, wiring, digital output, obstacle detection, line detection, object counting, calibration, troubleshooting, and project ideas.

## What You Will Learn

- How reflective IR sensors work
- IR sensor module pins and wiring
- Arduino Uno interfacing
- Digital sensor readings
- Obstacle detection
- Line detection
- Simple object counting
- Calibration and troubleshooting
- Practical robotics and automation uses

## Typical IR Sensor Module

| Pin | Function |
|---|---|
| VCC | Power input, commonly 5V |
| GND | Ground |
| OUT | Digital output |

Always check the labels and operating voltage on your exact module.

## How an IR Sensor Works

A typical reflective IR module contains an infrared LED and a receiver. The LED emits infrared light and the receiver detects reflected light from a nearby surface or object. A comparator circuit can turn the changing signal into a digital HIGH or LOW output.

Many modules include a potentiometer for adjusting the detection threshold. Output polarity varies between modules, so test the raw output instead of assuming that LOW or HIGH always means detection.

## Arduino Uno Wiring

| IR Sensor | Arduino Uno |
|---|---|
| VCC | 5V |
| GND | GND |
| OUT | Digital pin 2 |

Keep the wiring secure and make sure the sensor and Arduino share a common ground.

## Basic Sensor Test

```cpp
const int irPin = 2;

void setup() {
  pinMode(irPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  int state = digitalRead(irPin);
  Serial.print("IR output: ");
  Serial.println(state);
  delay(200);
}
```

Open the Serial Monitor at 9600 baud and move an object in front of the sensor. Record which output state corresponds to detection.

## Obstacle Detection Example

```cpp
const int irPin = 2;
const int ledPin = 13;

void setup() {
  pinMode(irPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  int sensorState = digitalRead(irPin);

  // Change LOW to HIGH if your module uses opposite logic.
  if (sensorState == LOW) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
}
```

This provides a simple first step before connecting the sensor to a motor driver or robot controller.

## Line Detection With Two IR Sensors

Two IR sensors can detect a contrasting track for a simple line-following robot.

Typical wiring:

- Left sensor OUT -> Arduino digital pin 2
- Right sensor OUT -> Arduino digital pin 3
- Both VCC pins -> 5V
- Both GND pins -> GND

A basic decision table is:

| Left sensor | Right sensor | Example action |
|---|---|---|
| Line | Line | Stop or continue straight, depending on the track |
| Line | No line | Adjust left |
| No line | Line | Adjust right |
| No line | No line | Continue straight or search |

The exact logic depends on the line color, sensor arrangement, and module polarity.

## Simple Object Counter

An IR sensor can detect an object passing a fixed point. A simple edge counter can be built like this:

```cpp
const int irPin = 2;
unsigned long count = 0;
int lastState = HIGH;

void setup() {
  pinMode(irPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  int currentState = digitalRead(irPin);

  if (lastState == HIGH && currentState == LOW) {
    count++;
    Serial.print("Objects detected: ");
    Serial.println(count);
    delay(150);
  }

  lastState = currentState;
}
```

For faster counting, replace the simple delay with a proper state machine or interrupt-based approach.

## Calibration

If your module has a small potentiometer, use it to set the detection threshold:

1. Upload the basic test sketch.
2. Open the Serial Monitor.
3. Place the target at the desired detection distance.
4. Adjust the potentiometer slowly.
5. Move the target away and back again.
6. Check that the output switches consistently.

Object color, surface reflectivity, sensor angle, ambient light, and distance can all affect detection.

## Troubleshooting

### Output never changes

Check VCC, GND, OUT wiring, and the Arduino pin number in the sketch.

### Detection logic is reversed

Some modules are active LOW and others are active HIGH. Use the basic test sketch to determine your module's actual behavior.

### Detection is unstable

Adjust the sensitivity control, improve sensor alignment, reduce strong ambient light where practical, and add software filtering when required.

### Works on the bench but fails on a robot

Motors can introduce electrical noise and voltage fluctuations. Use a suitable power arrangement, keep sensor wiring short, and connect grounds correctly.

## Practical Applications

IR sensors are useful in:

- Line follower robots
- Obstacle detection
- Object counters
- Edge detection
- Position sensing
- Simple automation systems
- Presence detection

For a detailed explanation of IR sensor operation, working principles, and applications, see the [IR Sensor Working Principle and Applications guide](https://vayuyaan.com/blog/ir-sensor-working-principle-and-applications/).

## Next Project Ideas

Try combining an IR sensor with:

- An L293D motor driver for a small robot
- Two or more sensors for line tracking
- An LCD or OLED for object counts
- A buzzer for proximity alerts
- A data logger for event counting

## More IR sensor reading

For a comparison of infrared and ultrasonic obstacle-detection methods, see the [IR vs ultrasonic sensor guide on Wix](https://infovayuyaan.wixsite.com/vayuyaan/post/ir-sensor-vs-ultrasonic-sensor).

## Safety and Testing

Use the correct supply voltage for your sensor and Arduino board. Disconnect power before changing wiring and avoid short circuits.

This repository is intended as a practical learning resource. Sensor modules differ, so verify the pin labels, operating voltage, and output polarity of the exact hardware you are using.

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.

## Further reading

For sensor pinout, wiring, output behaviour, and practical use cases, see the [IR sensor module guide](https://vayuyaan.com/blog/ir-sensor-module-infrared-sensor-complete-guide/).
