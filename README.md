# Smart Walker with Eddy Current Braking and Safety Features

## Overview  
This project is a smart assistive mobility system designed to enhance user safety using a **Halbach array-based eddy current braking mechanism**. It integrates obstacle detection, fall detection, and emergency lighting with a **self-powered dynamo system**, eliminating the need for batteries.

## Key Features  
- Real-time obstacle detection with automatic braking  
- Halbach array-based eddy current braking (contactless & smooth)  
- Fall detection with buzzer alert system  
- LDR-based automatic emergency lighting  
- Dynamo-powered system (battery-free operation)  
- Compact and user-friendly design  

## System Architecture  
The system consists of:  
- Microcontroller (Arduino) for processing and control  
- Ultrasonic sensor for obstacle detection  
- MPU6050 sensor for fall detection  
- LDR for ambient light sensing  
- Eddy current braking mechanism (Halbach array + aluminum disk)  
- Dynamo generator for power supply  

## Hardware Components  
- Arduino (or equivalent microcontroller)  
- Ultrasonic Sensor  
- MPU6050 (Accelerometer + Gyroscope)  
- Halbach Array Magnets  
- Aluminum Disk  
- Dynamo Generator  
- LDR  
- Buzzer  
- LEDs  

## Software & Technologies  
- Embedded C / Arduino IDE  
- Sensor interfacing and signal processing  
- Real-time control logic for braking and alerts  

## Working  
- Ultrasonic sensor continuously detects obstacles in front of the walker  
- On detection, the system automatically activates braking for safety  
- MPU6050 monitors tilt and detects sudden falls, triggering a buzzer alert  
- Dynamo generates power from wheel motion to run all electronics  
- LDR detects low-light conditions and activates emergency lighting  

## Results  
- Achieved smooth and contactless braking using eddy current principle  
- Improved user safety with real-time obstacle and fall detection  
- Eliminated battery dependency using dynamo power generation  
- Reliable performance in varying environmental conditions  

## Applications  
- Elderly mobility assistance  
- Rehabilitation support systems  
- Assistive healthcare devices  
- Smart mobility solutions  

## Future Improvements  
- IoT-based alert system to notify caregivers  
- GPS tracking for real-time location monitoring  
- Mobile app integration  
- AI-based fall prediction and gait analysis  
