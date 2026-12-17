# My Desk Pet!

<img width="1076" height="457" alt="image" src="https://github.com/user-attachments/assets/82833643-a06b-4bb9-914b-2d95ad08a985" />

**This is Starbie, my first hardware project. Starbie is a tiny digital pet: basically a desktop Tamagotchi. Instead of pressing controls, you interact with it by physically moving the board.**

This is my first project in PCB design and I hope to make much bigger and better designs in the future!


## Features:
- Has 2 Clicky **Cherry MX** buttons to interact with the pet
- A **DHT11 Sensor** that can tell the humidity and temperature
- An **MPU6050 Accelerometer/Gyroscope** to track tilt and how rotates in 3D space
- A **0.94 inch OLED screen** to display the Tomagachi
- A **radial menu** that can be interacted with by tilting the actual pet

## PCB Layout:

<img width="1448" height="486" alt="image" src="https://github.com/user-attachments/assets/3b94fc73-ac31-44f7-b833-14bc03245108" />

## Schematics:

<img width="1313" height="573" alt="image" src="https://github.com/user-attachments/assets/c93a1688-047f-4a54-8123-dcc39168941c" />

## Firmware:

Attached an Arduino sketch **Seeed XIAO ESP32-C3**. It drives the 128×64 OLED display, reads the DHT11 and MPU6050 sensors, and manages pet state across three views:

* **Pet View (Default):** Shows the animated 32×32 Starbie sprite wandering across the screen.
* **Radial Menu (Button 1):** Opens a 4-way tilt-controlled menu (**NAP**, **PLAY**, **FEED**, **PET**) with automatic center calibration; press Button 1 again to confirm.
* **Stats View (Button 2):** Displays progress bars for **Joy**, **Energy**, and **Fullness** alongside live temperature (°C) and humidity (%) readings.

And shaking the board makes the pet wiggle (and wakes it from naps).

## BOM:

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
| :--- | :---: | :--- | :---: | :---: | :--- |
| Display_128x64_096_I2C | 1 | AliExpress | $1.05 | $1.05 | [Link](https://www.aliexpress.com/item/1005006783215094.html) |
| Aosong DHT11 | 1 | AliExpress | $1.05 | $1.05 | [Link](https://www.aliexpress.com/item/1005009073170322.html) |
| XIAO ESP32-C3 | 1 | AliExpress | $2.44 | $2.44 | [Link](https://www.aliexpress.com/item/1005007427033011.html) |
| 10k Resistor | 1 | AliExpress | $1.05 | $1.05 | [Link](https://www.aliexpress.com/item/1005009874290254.html) |
| Cherry Push Buttons | 1 | AliExpress | $1.05 | $1.05 | [Link](https://www.aliexpress.com/item/1005006998132061.html) |
| 2.54mm Single Row Male Pin Header 1x8 | 1 | AliExpress | $1.05 | $1.05 | [Link](https://www.aliexpress.com/item/1005007563971977.html) |
| PCB | 1 | JLCPCB | $2.81 | $2.81 | [Link](https://cart.jlcpcb.com/quote) |
| MPU6050 | 1 | AliExpress | $1.05 | $1.05 | [Link](https://www.aliexpress.com/item/1005013135493417.html) |
| Keycaps | 1 | AliExpress | $1.41 | $1.41 | [Link](https://www.aliexpress.com/item/1005013363777380.html) |
| **Estimated total shipping** | 1 | | | **$11.95** | |
| **Grand Total** | | | | **$24.91** | |
