# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Mukeshwaran | **Reg. No.:** | 26016869|
|---|---|---|---|
| **Date:** | 28-11-2026| **Batch / Section:** |1st-year |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="720" height="1600" alt="WhatsApp Image 2026-11-28 at 15 48 41 (1)" src="https://github.com/user-attachments/assets/e9a0d8a8-38ab-4ca0-a806-0dbfd5cfceec" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="720" height="1600" alt="WhatsApp Image 2026-11-28 at 15 48 41" src="https://github.com/user-attachments/assets/7ad68f6c-11a7-4c13-81f8-2c28d3263655" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="616" height="315" alt="530217900-9f64cd5a-5c6d-459c-b46e-878d14b1aa4b" src="https://github.com/user-attachments/assets/ef5a7b09-e9a6-42cf-9ecb-b47e55e9fe0e" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="602" height="322" alt="530217956-b3d6f2cf-915c-4750-80f2-7cca86e74957" src="https://github.com/user-attachments/assets/0d3aad6c-365e-4686-a5a6-631064586112" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation 

<img width="1549" height="1497" alt="WhatsApp Image 2026-11-28 at 15 53 15" src="https://github.com/user-attachments/assets/22e2849f-e90a-436e-822f-f4c1248d5522" />

### B. Load regulation

<img width="1672" height="1561" alt="WhatsApp Image 2026-11-28 at 15 53 15 (1)" src="https://github.com/user-attachments/assets/a062f88c-afc1-41ea-9a51-60e1fc0347ec" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.
]
## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
