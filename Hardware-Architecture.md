---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* Adafruit 1.0 L293D Motor Driver
* TCRT5000 3-Channel Line Sensor
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 2 N20 500RPM or 1000RPM 6V Geared DC Motor
* 2 N20 Motor Bracket
* Caster Wheel
* Laser Cut Acrylic
* 3M Nuts, Bolts, Spacers

---

## 🔋 System Diagram
```
BAT 2S → Switch → Fuse → L293D → Motors
                 └→ 5V BUCK → Arduino → TCRT5000
Common GND. Signals: Arduino ↔ L293D inputs; sensors → Arduino.
```

---

## ⚙️ Power Flow
* battery → motor driver → motors; battery → 5V regulator → Arduino & sensors.
* Keep wiring short and add decoupling capacitors across motor supply.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.