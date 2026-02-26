#🌊 DeepTech AUV Main Board | STM32 Black Pill
This repository contains the hardware design files for the DeepTech AUV Main Board, a robust interface shield designed for the STM32 Black Pill. This board acts as the central nervous system for underwater AUVs, managing thruster signals, sensor data, and robotic manipulation.

#🧩 Hardware Features
-🔌 Power & Logic Indicators
On-board Regulation: Integrated LM1117T 3.3V regulator to ensure clean logic power for the Sensors.

-Dual Status LEDs:

🔴 5V LED: Confirms main power input from the battery.

🔵 3.3V LED: Confirms regulated output for sensors.

Dedicated 5V Source: Screw terminal  for external 5V power distribution.

#⚓ Propulsion & Manipulation
-8× Thruster Headers (ESC1 to ESC8): Organized bank for PWM signal output, each with GND, 5V, and Signal for standard ESCs.

-Robotic Gripper Port: 1× Dedicated Servo pin header specifically designed to control a Robotic Gripper (Maneuvering/Sampling).

#🌊 Underwater Sensing Suite
-Integrated MPU9250: Dedicated header for the 9-axis Inertial Measurement Unit (IMU) to monitor pitch, roll, and heading.

-Depth Sensor Header: 4-pin interface for digital/analog pressure sensors (e.g., MS5837).

-Extra Analog Bank: 3 additional analog headers (A11, A12, GND...) for leak detection sensors or battery voltage monitoring.

#📡 Communication Ports
-Extra I²C Port: For external sensors or status displays.

-Extra UART Port: Dedicated serial communication for the ROV tether (RS485/UDP Bridge).

#🏗 Mechanical & Electrical Specs
-Controller: STM32 Black Pill .

#Voltage Regulator: LM1117T (800mA max).

P#ower Stability: Includes 10uF C2/C3 capacitors to filter noise from the Gripper servo and ESCs.

#Form Factor: Compact design with 4x M3 Mounting holes for ROV enclosure integration.
