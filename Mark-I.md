# Design
This version uses the open-source [Spotmicro](https://www.thingiverse.com/thing:3445283) design made by [Deok-yeon Kim](https://www.thingiverse.com/KDY0523/about).

![](https://i.imgur.com/DnC05HW.jpg)
![](https://i.imgur.com/EcspHmH.jpg)

# Hardware
1. [Nvidia Jetson Nano](https://www.nvidia.com/en-gb/autonomous-machines/embedded-systems/jetson-nano/)
2. [Adafruit PWM/Servo Driver - I2C interface](https://www.adafruit.com/product/815)
3. [Adafruit IMU Fusion breakout - Bosch BNO055](https://www.adafruit.com/product/2472)
4. 12x MG996R servo motor

# Considerations
The robot is able to stand still with no issue, assuming the standard positions tested in the simulations.
However the (very cheap) servo motors are really unreliable when they run a control policy, being unable to sustain the robot weight.     
