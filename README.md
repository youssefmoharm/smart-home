# Smart Home: six sensor circuits on a breadboard

A digital logic course project that builds the sensing layer of a smart home from discrete parts: no microcontroller, just sensors, BC547 transistors, a 555 timer and a 9 V battery. Each circuit turns a physical event (rain, darkness, touch, gas, flame) into a light or a sound.

**Team:** Youssef Moharm, Yassin Ali Attia, Wessam Yehia, Nour Rashed

The full write-up with connection steps is in [`logic rep.pdf`](logic%20rep.pdf) (18 pages).

## The circuits

| # | Circuit | Detects | Output | Key parts |
|---|---|---|---|---|
| 1 | Rain alarm | Water on the sensor pad | Buzzer | Rain sensor module (DO pin), buzzer |
| 2 | Dark-activated light | Low ambient light | LED | LDR, BC547, 10 kΩ / 330 Ω resistors |
| 3 | Traffic light | Timed sequence | Red, yellow, green LEDs | 555 timer (astable), resistors, capacitor |
| 4 | Touch switch | A finger on the input wire | LED | BC547, 10 MΩ resistor |
| 5 | Gas leak detector | Flammable gas (LPG, methane) | LED | MQ-series gas sensor, BC547, 10 kΩ / 1 kΩ |
| 6 | Fire alarm | Light from a flame | Buzzer and red LED | Photodiode, BC547, 100 kΩ / 220 Ω |

All six run from a 9 V battery on a solderless breadboard.

## The common pattern

Five of the six circuits use the same idea: **a sensor controls the base current of a BC547 NPN transistor, and the transistor switches the load.**

```
            +9 V
             │
          [ load ]   LED + resistor, or buzzer
             │
             C
  sensor ──B─┤  BC547
             E
             │
            GND
```

- When the sensor lets enough current into the base (water bridges the pads, a finger touches the wire, gas lowers the MQ sensor's resistance, flame light hits the photodiode), the transistor turns on and current flows through the load.
- In the dark-activated light, the LDR and a fixed resistor form a voltage divider on the base. In darkness the LDR's resistance rises, so the base voltage rises and the LED turns on.
- The traffic light is the odd one out. A 555 timer in astable mode produces a steady square wave on pin 3, and the resistor and capacitor values set its timing (`f ≈ 1.44 / ((R1 + 2·R2)·C)`).

## Safety note

The gas and fire circuits are classroom demonstrations, not safety devices. A real home needs certified smoke and gas alarms.

## Corrections to the report

These are small inconsistencies spotted while summarising the PDF. They are listed here so readers aren't confused:

- **Rain alarm.** The parts list has no transistor, but the "Testing the circuit" steps refer to one. The breadboard steps match a rain sensor *module* whose digital output (DO) drives the buzzer directly.
- **Dark-activated light.** The objective and "Materials" mention a 100 kΩ resistor, but the wiring steps use 10 kΩ (divider) and 330 Ω (LED). The wiring steps are the ones to follow. The page still has a placeholder that reads "Insert a diagram here".
- **Traffic light.** A single 555 output (pin 3) is only high or low, so on its own it can alternate two LEDs, not cycle red, yellow and green. A full three-light sequence is usually built by feeding the 555 clock into a CD4017 decade counter and taking the LEDs from its outputs.
- **Gas sensor.** The text names both the MQ-2 and the MQ-5. Either works for LPG and methane, but the build should say which one was used.
