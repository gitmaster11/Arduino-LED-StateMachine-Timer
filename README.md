# Arduino LED State Machine Timer

This project demonstrates how to control multiple LEDs using a **Finite State Machine (FSM)** approach with **Timer1 interrupts** on Arduino.

The system is designed in an **industrial-style non-blocking logic**, without using `delay()`.

---

## 🚀 Features

- Timer1 based 1-second tick (no `delay()`)
- Interrupt-driven timing
- Finite State Machine (FSM) architecture
- START / STOP button control
- Sequential LED operation
- Loop counter logic
- All LEDs ON for 3 seconds after 3 full cycles
- Clean and scalable code structure

---

## 🧠 Working Logic

### States Used:
- `ISH` – Idle state (waiting for START)
- `ALL_ON` – LEDs turn ON sequentially (1 second per LED)
- `ALL_ON2` – All LEDs ON for 3 seconds
- `ALL_OFF` – All LEDs OFF, system resets

### Flow:
1. Press **START**
2. LEDs turn ON one by one
3. After 3 full cycles → all LEDs ON for 3 seconds
4. LEDs turn OFF
5. System returns to IDLE
6. Press **START** again to repeat

---

## 🔌 Pin Configuration

| Component | Pin |
|---------|-----|
| LED 1 | 2 |
| LED 2 | 3 |
| LED 3 | 4 |
| START Button | 5 |
| STOP Button | 6 |

> Buttons use `INPUT_PULLUP` logic (active LOW)

---

## ⏱ Timer Configuration

- Timer: **Timer1**
- Mode: **CTC**
- Interval: **1 second**
- Prescaler: **1024**

---

## 📦 Requirements

- Arduino UNO / Nano / Mega
- LEDs + resistors
- 2 push buttons
- Arduino IDE

---

## 📚 Concepts Covered

- Embedded C/C++
- Timer Registers
- Interrupt Service Routine (ISR)
- Non-blocking logic
- Finite State Machine (FSM)
- Industrial-style sequencing

---

## 🧑‍💻 Author

Bekmurod360  
Learning Embedded Systems & Arduino

---

## 📜 License

MIT License
