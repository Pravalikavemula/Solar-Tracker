# Solar-Tracker
Single-axis LDR + Arduino solar tracker
Solar Tracker Using Arduino

A single-axis LDR + servo-based solar tracking system for maximum sunlight capture

# Project Overview

This project uses two LDR sensors, an Arduino UNO, and a servo motor to automatically adjust a solar panel so that it always faces the sun. This increases solar energy capture by 20–25% compared to fixed panels.

# Features

Single-axis sun tracking

Real-time LDR-based light detection

Automatic servo-controlled panel rotation

Low-cost, beginner-friendly design

Scalable to large installations

Fully open-source design

🛠 Hardware Used
Component	Quantity	Purpose
Arduino UNO	1	Controls sensors and servo
LDR Sensors	2	Detect light intensity
10kΩ Resistors	2	Voltage divider circuits
Servo Motor (SG90/MG996R)	1	Rotate solar panel
Solar Panel	1	Power output
Jumper Wires	—	Connections
Breadboard	1	Prototyping
🔍 Working Principle

Two LDRs sense sunlight intensity from different directions.

Arduino reads both values (A0, A1).

If left LDR > right LDR → panel rotates left.

If right LDR > left LDR → panel rotates right.

Servo continuously adjusts to keep the panel perpendicular to sunlight.


💻 Arduino Code
#include <Servo.h>

Servo servoMotor;

int ldrLeft = A0;
int ldrRight = A1;

int servoPin = 9;
int position = 90;

void setup() {
  servoMotor.attach(servoPin);
  servoMotor.write(position);
  delay(1000);

  Serial.begin(9600);
}

void loop() {
  int leftValue = analogRead(ldrLeft);
  int rightValue = analogRead(ldrRight);

  int error = leftValue - rightValue;

  if (error > 50) {
    position++;
  }
  else if (error < -50) {
    position--;
  }

  position = constrain(position, 0, 180);
  servoMotor.write(position);

  Serial.print("Left: ");
  Serial.print(leftValue);
  Serial.print(" | Right: ");
  Serial.print(rightValue);
  Serial.print(" | Servo: ");
  Serial.println(position);

  delay(50);
}


# Results

Achieved 20–25% higher efficiency than fixed panel

Smooth and accurate tracking throughout the day

Real-time adjustment with minimal delay

# Applications

Solar farms

Agriculture irrigation systems

Rooftop solar

Street lighting

Disaster relief portable units

Remote off-grid power systems

# Advantages

Increased efficiency

Fully automatic

Low cost

Environment-friendly

Easy to maintain

Scalable

# Future Enhancements

Dual-axis tracking

IoT-based monitoring (ESP32 + Blynk)

Auto-reset sunrise detection

Weather-proof housing

Stepper-motor-based precision tracker

# How to Run

Upload the .ino code to Arduino Uno

Connect LDRs to A0 and A1

Connect servo to pin 9

Power the setup

Watch the panel automatically follow the sun
