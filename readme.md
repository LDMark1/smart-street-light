# 📡 IoT Monitoring System using Node-RED, MQTT (Mosquitto), and ESP8266

This project uses **Node-RED**, **Mosquitto MQTT**, and an **ESP8266 microcontroller** to create a real-time IoT monitoring and control system.
It collects **distance**, **temperature**, and **light status**, and provides **manual + sensor-based control** of a light using MQTT messages.

---

## 🚀 Features

### **ESP8266**

* Sends **distance** data using an ultrasonic sensor
* Sends **temperature** data using a thermistor
* Sends **light status** (ON/OFF)
* Receives MQTT messages to:

  * Turn light **ON**
  * Turn light **OFF**
  * Switch to **sensor mode**
  * Switch to **manual mode**
* Buzzer alert when distance < 5cm
* Motion detection using PIR sensor

---

### **Node-RED Dashboard**

Includes:

* 📊 Distance gauge
* 📈 Distance live chart
* 💡 Light status gauge
* 🌡️ Temperature gauge
* 📈 Temperature live chart
* 🕹️ Control buttons:

  * ON
  * OFF
  * Manual mode
  * Sensor mode

All connected through Mosquitto MQTT.

---

## 🔌 Hardware Used

* ESP8266
* Ultrasonic sensor (HC-SR04)
* PIR motion sensor
* Thermistor (analog sensor)
* Buzzer
* LED or light output
* Required resistors and wiring

---

## 🔧 Software Used

* **Arduino IDE** (for ESP8266 code)
* **Node-RED** (for dashboard UI)
* **Mosquitto MQTT broker**
* **MQTT topics used:**

  * Publish:

    * `device/event` → Distance
    * `test/Temp` → Temperature
    * `test/light` → Light status
  * Subscribe:

    * `device/led` → LED control messages

## 📊 MQTT Topics Overview

| Feature       | Topic          | Direction | Description                       |
| ------------- | -------------- | --------- | --------------------------------- |
| Distance      | `device/event` | Publish   | Sends distance every second       |
| Temperature   | `test/Temp`    | Publish   | Sends temperature                 |
| Light status  | `test/light`   | Publish   | Sends 0 or 1                      |
| Light control | `device/led`   | Subscribe | Commands for ON/OFF/Manual/Sensor |

---

## 🖼️ Node-RED Dashboard Includes:

* **Distance** → gauge + live chart
* **Temperature** → gauge + live chart
* **Light** → text + gauge + chart
* **Control Buttons**

  * ON
  * OFF
  * Manual
  * Sensor

---

## 🧠 How It Works (Flow Summary)

1. ESP8266 connects to WiFi
2. Connects to Mosquitto MQTT
3. Publishes:

   * Distance
   * Temperature
   * Light state
4. Node-RED displays everything on the dashboard
5. User interacts with UI to send MQTT control messages
6. ESP8266 reads those messages and switches modes or toggles the LED
