# STM32 Temperature Monitoring System

## **Overview**

This project implements a real-time temperature monitoring system using an STM32 microcontroller and an I2C-based digital temperature sensor.

The system reads temperature data from an Adafruit SI7021 sensor, processes the raw data using the sensor’s conversion formula, and displays the result on an LCD. UART is used for debugging and validation during development.

This project demonstrates core embedded systems concepts including I2C communication, peripheral configuration, and real-time data handling in C.
---

## **Features**

* I2C communication with SI7021 temperature sensor
* Real-time temperature measurement (**Celsius to Fahrenheit conversion**)
* LCD output using an I2C interface
* UART debugging output (**115200 baud**)
* I2C device scanning for debugging and validation

---

## **Key Concepts Demonstrated**

* STM32 HAL driver usage
* I2C master communication (**transmit and receive**)
* Polling-based sensor data acquisition
* Raw data processing and conversion
* Peripheral initialization (**GPIO, I2C, UART**)

---

## **Tech Stack**

* **Microcontroller:** STM32
* **Language:** C
* **IDE:** STM32CubeIDE
* **Sensor:** Adafruit SI7021 (I2C)
* **Display:** 16x2 LCD (I2C interface)
* **Protocols:** I2C, UART

---

## **Hardware Configuration**

* **I2C1 pins:**

  * PB8 → SCL
  * PB9 → SDA
* **I2C clock speed:** 400 kHz
* **Sensor address:** 0x40

---

## **How It Works**

1. Initialize system peripherals (**GPIO, I2C, UART**)
2. Scan the I2C bus to detect connected devices
3. Send temperature measurement command (0xF3) to the sensor
4. Wait for measurement to complete
5. Read raw temperature data (2 bytes)
6. Convert raw data to Celsius using the SI7021 formula
7. Convert Celsius to Fahrenheit
8. Output the result on the LCD and output via UART for debugging

---

## **Project Structure**

* **Core/** – Application code
* **Drivers/** – HAL drivers and device libraries
* **Debug/** – Build artifacts (excluded from version control)

---

## **Author**

Wesam Khalil
