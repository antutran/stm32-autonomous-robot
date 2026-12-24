# STM32F411 autonomous robot

A two-wheel-drive robot. An STM32F411 controls the motors and sensors. A computer runs the camera, lane tracking and YOLO sign detection, and sends commands to the board over USB.

## Hardware

- STM32F411CEU6
- Encoder motors (1320 counts per revolution) with 65 mm wheels
- MPU6050 for the turning angle
- OLED screen with a menu
- TB6612FNG motor driver
- Own PCB, 83 x 77 mm, drawn in EasyEDA

<img src="hardware/pcb_top.png" width="480" alt="PCB, top side">

The battery plugs into the board. Three converter modules make 12 V for the motors, 5 V, and 3.3 V for the STM32 and sensors. There is also a 5 V output for a Jetson.

| Pins | Use |
| --- | --- |
| PA8, PA9 | Motor PWM |
| PB10, PB2, PB12, PB13 | Motor direction |
| PA0, PA1 and PA6, PA7 | Encoders |
| PB6, PB7 | I2C for the MPU6050 and OLED |
| PA4, PA5, PA2, PA10 | Buttons |
| PB3, PB4, PB5 | LEDs |

[Schematic](hardware/schematic.png)

## Build and run

- Firmware (PlatformIO, upload by DFU): `pio run -t upload`
- Vision: `pip install -r requirements.txt`, set `SERIAL_PORT` in `python/robot_auto_pilot.py`, then run `python python/robot_auto_pilot.py`

## Where to look

- `hardware/`: schematic and PCB image
- `src/`: firmware (`main.c`, `motor.c`, `mpu6050.c`, `oled.c`)
- `python/`: lane processing and YOLO tests
