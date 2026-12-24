# STM32F411 autonomous robot

A two-wheel-drive robot. An STM32F411 controls the motors and sensors. A computer runs the camera, lane tracking and YOLO sign detection, and sends commands to the board over USB.

## Hardware

- STM32F411CEU6
- Encoder motors (1320 counts per revolution) with 65 mm wheels
- MPU6050 for the turning angle
- OLED screen with a menu

## Build and run

- Firmware (PlatformIO, upload by DFU): `pio run -t upload`
- Vision: `pip install -r requirements.txt`, set `SERIAL_PORT` in `python/robot_auto_pilot.py`, then run `python python/robot_auto_pilot.py`

## Where to look

- `src/`: firmware (`main.c`, `motor.c`, `mpu6050.c`, `oled.c`)
- `python/`: lane processing and YOLO tests
