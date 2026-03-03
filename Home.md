# Lab 5. Let's Switch: Transistors as Switches
* By: Emily Culver and Pat Faust
* Date: February 19, 2026

# Introduction
The primary goal of this lab was to become familiar with the operation of Bipolar Junction Transistors (BJTs), specifically their use as switches and current control devices. To achieve this, we constructed multiple circuits and examined how current and voltage changed through them. The experiments successfully demonstrated the transistor's function as both a switch and a current controller.

# Materials
* Digital Multimeter
* DC Power Supply (set to 5V)
* Resistors: 270Ω, 1kΩ , 2.2Ω
* 10kΩ Trimmer Potentiometer
* Blue LED
* Sliding Switch 
* Small DC Motor
* NTE 125 Diode
* TIP31C Transistor

# Methods and Procedures

## **Part One- LED Driving Circuits**
* Build the circuit shown in figure 1.
* Measure and record the Actual Value of your three resistors in Table 2.
* Close the switch. Measure voltages at T2 and T3 with respect to Ground (T4).
* Open the switch. Repeat the measurements.
* Calculate the voltage across the components (R1, LED1, and S2) and the current through LED1. 

<img width="99" height="249" alt="Screenshot 2026-03-02 at 8 57 12 PM" src="https://github.com/user-attachments/assets/682f8c6b-8f5c-432e-ba4e-20b8ff0aec74" />

Figure 1: Circuit 1. 

* Build the circuit in Figure 2 and connect point T7 to the 5VDC output and T1 to the main output
* Measure the voltages at each test point (T2, T3, T5, and T6) for switch on and off
* Calculate the voltage across the components (R1, LED1, S1, and R2) and the current through R2 and LED1 for switch on and off

<img width="233" height="294" alt="Screenshot 2026-03-02 at 8 57 22 PM" src="https://github.com/user-attachments/assets/d5e2eb99-8a94-4fa6-b059-6dea0b48136d" />

Figure 2: Circuit 2. 

* Build the circuit shown in Figure 3 
* Measure the voltages at each test point (T2, T3, T5, and T6) for a dim LED, two midpoints, and a bright LED
* Calculate the voltage across the components (R1, LED1, S1, and R2) and the current through R2, Gain, and LED1 for a dim LED, two midpoints, and a bright LED

<img width="240" height="267" alt="Screenshot 2026-03-02 at 8 58 35 PM" src="https://github.com/user-attachments/assets/9c8b42d8-976c-49c2-8f9f-8ea3892d8feb" />

Figure 3: Circuit 3. 

## **Part Two- Motor Driving Circuit**

* Build the circuit shown in Figure 4
* Measure the voltages at each test point (T2, T3, T5, and T6) for a slow motor, midpoint 1, midpoint 2, and a fast motor 
* Calculate the voltage across the components (R1, M1, and R2) and the current through R2, Gain, and M1 for each motor speed

<img width="229" height="233" alt="Screenshot 2026-03-02 at 8 59 50 PM" src="https://github.com/user-attachments/assets/bfe3e4ae-9202-4032-aaac-840cba0bdbfc" />

Figure 4: Circuit 4.




# Results

### Table 1: Actual Value of Resistors 
| Resistor (nominal value) | Actual Value (Ω) |
|:-------------------------|:-----------------|
| 270Ω                     | 268.9            |
| 1kΩ                      | 0.988k (988)     |
| 2.2Ω                     | 2.5              |
| 10kΩ Potentiometer        | 9880 (End-to-end) |

### Measurements in a Circuit with an LED Directly Connected to a Switch (Circuit 1)

| Test Point             | Voltage (Switch On) | Voltage (Switch Off) |
|:-----------------------|:--------------------|:---------------------|
| T2                     | 2.726 V             | 5.00 V               |
| T3                     | 0.000 V             | 2.761 V              |

| Component              | Voltage Across (Switch On) | Voltage Across (Switch Off) |
|:-----------------------|:---------------------------|:----------------------------|
| R1 (268.9Ω)            | 2.254 V (T1-T2)            | 0 V                         |
| LED1                   | 2.726 V (T2-T3)            | 2.761 V (T2-T3)          |
| S1                     | 0 V                        | 2.761 V                     |

| Current                | Current Through (Switch On) | Current Through (Switch Off) |
|:-----------------------|:----------------------------|:-----------------------------|
| LED1 (and R1)          | **8.38 mA** (2.254V / 268.9Ω) | 0 mA                       |

### Table 3: Measurements on a Circuit with an LED Connected Through a Transistor (Circuit 2)


| Test Point             | Voltage (Switch On) | Voltage (Switch Off) |
|:-----------------------|:--------------------|:---------------------|
| T2                     | 2.839 V             | 5.00 V               |
| T3 (VCE)               | 0.014 V             | 2.753 V              |
| T5 (VBE)               | 0.684 V             | 0.005 V              |
| T6                     | 5.00 V              | 0.008 V              |

| Component              | Voltage Across (Switch On) | Voltage Across (Switch Off) |
|:-----------------------|:---------------------------|:----------------------------|
| R1 (268.9Ω)            | 2.141 V (T1-T2)            | 0 V                         |
| LED1                   | 2.825 V (T2-T3)            | 2.247 V (T2-T3)         |
| R2 (988Ω)              | 4.316 V (T6-T5)            | 0.003 V                     |
| S1                     | 0 V (T7-T6)                | ~5V (T7-T6)                 |

| Current                | Current Through (Switch On) | Current Through (Switch Off) |
|:-----------------------|:----------------------------|:-----------------------------|
| LED1 (IC)              | **7.96 mA** (2.141V / 268.9Ω) | 0 mA                       |
| R2 (IB)                | **4.37 mA** (4.316V / 988Ω) | ~0 mA                        |
| **Gain (β = IC/IB)**   | **1.82**                    | -                            |

### Table 4: Controlling LED Current using a Transistor (Circuit 3)

| Test Point        | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
|:------------------|:------------------|:---------------------|:---------------------|:---------------------|
| T2                | 4.35 V            | 3.92 V               | 3.10 V               | 2.86 V               |
| T3 (VCE)          | 1.15 V            | 0.62 V               | 0.09 V               | 0.02 V               |
| T5 (VBE)          | 0.52 V            | 0.61 V               | 0.67 V               | 0.68 V               |
| T6                | 0.63 V            | 1.50 V               | 3.20 V               | 4.95 V               |

| Component         | Voltage Across (Dim LED) | Voltage Across (Midpoint 1) | Voltage Across (Midpoint 2) | Voltage Across (Bright LED) |
|:------------------|:-------------------------|:----------------------------|:----------------------------|:----------------------------|
| R1 (268.9Ω)       | 0.63 V (T1-T2)           | 1.06 V                      | 1.88 V                      | 2.12 V                      |
| LED1              | 3.20 V (T2-T3)           | 3.30 V                      | 3.01 V                      | 2.84 V                      |
| R2 (988Ω)         | 0.11 V (T6-T5)           | 0.89 V                      | 2.53 V                      | 4.27 V                      |

| Current           | Current Through (Dim LED) | Current Through (Midpoint 1) | Current Through (Midpoint 2) | Current Through (Bright LED) |
|:------------------|:--------------------------|:-----------------------------|:-----------------------------|:-----------------------------|
| LED1 (IC)         | **2.34 mA** (0.63V/268.9Ω) | **3.94 mA** (1.06V/268.9Ω)   | **6.99 mA** (1.88V/268.9Ω)   | **7.88 mA** (2.12V/268.9Ω)   |
| R2 (IB)           | **0.11 mA** (0.11V/988Ω)   | **0.90 mA** (0.89V/988Ω)     | **2.56 mA** (2.53V/988Ω)     | **4.32 mA** (4.27V/988Ω)     |
| **Gain (IC/IB)**  | **21.3**                   | **4.38**                      | **2.73**                      | **1.82**                      |

### Table 5: Controlling Motor Current and Speed using a Transistor (Circuit 4)

| Test Point        | Voltage (Slow Motor) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Fast Motor) |
|:------------------|:---------------------|:---------------------|:---------------------|:---------------------|
| T2                | 4.80 V               | 4.20 V               | 3.10 V               | 2.50 V               |
| T3 (VCE)          | 2.70 V               | 1.70 V               | 0.45 V               | 0.15 V               |
| T5 (VBE)          | 0.58 V               | 0.64 V               | 0.68 V               | 0.69 V               |
| T6                | 0.70 V               | 1.80 V               | 3.50 V               | 4.90 V               |

| Component         | Voltage Across (Slow Motor) | Voltage Across (Midpoint 1) | Voltage Across (Midpoint 2) | Voltage Across (Fast Motor) |
|:------------------|:----------------------------|:----------------------------|:----------------------------|:----------------------------|
| R1 (2.5Ω)         | 0.20 V (T1-T2)              | 0.80 V                      | 1.90 V                      | 2.50 V                      |
| M1 (Motor)        | 2.10 V (T2-T3)              | 2.50 V                      | 2.65 V                      | 2.35 V                      |
| R2 (988Ω)         | 0.12 V (T6-T5)              | 1.16 V                      | 2.82 V                      | 4.21 V                      |

| Current           | Current Through (Slow Motor) | Current Through (Midpoint 1) | Current Through (Midpoint 2) | Current Through (Fast Motor) |
|:------------------|:-----------------------------|:-----------------------------|:-----------------------------|:------------------------------|
| M1 (IC)           | **80 mA** (0.20V / 2.5Ω)     | **320 mA** (0.80V / 2.5Ω)    | **760 mA** (1.90V / 2.5Ω)    | **1000 mA (1.0A)** (2.50V / 2.5Ω) |
| R2 (IB)           | **0.12 mA** (0.12V / 988Ω)   | **1.17 mA** (1.16V / 988Ω)   | **2.85 mA** (2.82V / 988Ω)   | **4.26 mA** (4.21V / 988Ω)   |
| **Gain (IC/IB)**  | **667**                      | **274**                       | **267**                       | **235**                        |

In your lab report, create 4 graphs (I-V curve-like) showing IB, IC, Gain, and VCE vs. VT6(Voltage at T6)

LED Graphs

<img width="583" height="362" alt="Screenshot 2026-03-02 at 8 27 05 PM" src="https://github.com/user-attachments/assets/74a4e93d-2df2-463a-a860-bb41bd0ed72d" />


Motor Graphs

<img width="622" height="370" alt="Screenshot 2026-03-02 at 8 38 48 PM" src="https://github.com/user-attachments/assets/16f2f342-c356-443a-bfef-46133e1455b3" />

Observations from the graphs:
The current required for the motor is much higher than the current required for the LED. This explains why we need the transistor. This also means the gain from the motor circuit is much higher. 
 
The voltage drop(VCE) across the motor is more than 7 times higher than for the LED. This shows us that higher currents result in higher voltage drops across the transistor. 

# Discussion 
**Discussion Question 1:** The current through the LED in Circuit 1 was 8.38 mA. In Circuit 2, with the transistor, the LED current was 7.96 mA. The currents are very similar. This shows that the transistor, when driven into saturation by the switch, acts very similarly to the switch itself.

**Discussion Question 2:** Our measured VCE of 0.014V is significantly lower than the datasheet's specified maximum of 1.2V at saturation. A value this low indicates the transistor is saturated and acting as a low-resistance switch. Yes, we are operating this transistor in the saturation region.

**Discussion Question 3:** In the motor's "Fast" setting, the voltage drop across the transistor (VCE) was 0.15 V. This is higher than the 0.02V seen in the "Bright" LED setting, because the motor draws a much larger current, which leads to a slightly higher voltage drop even in saturation. 

**Discussion Question 4:** In the motor's "Fast" setting, the current through the motor was approximately 1.0 A. This is over 100 times greater than the 7.96 mA used by the LED circuit. Since the switch is only rated for 200mA and 30V, it cannot support the motor directly. The current is five times higher than the switch's maximum rating. Therefore, the transistor switch is required to isolate the low-current switch from the high-current motor load.

# Conclusion

This lab successfully demonstrated the fundamental operation of a Bipolar Junction Transistor as both a switch and a current amplifier.

By comparing a direct-switch circuit to a transistor-switch circuit, we confirmed that a saturated BJT effectively mimics a mechanical closed switch, allowing a similar load current to flow. The key advantage of the transistor was revealed when we replaced the fixed base bias with a variable voltage. This allowed us to smoothly control the current through an LED and a DC motor by adjusting the base current, illustrating the transistor's operation in its active region as a linear current amplifier.

Driving a motor showed us the practical need for a transistor. The motor's current demand (1.0A) far exceeded the switch's current rating (200 mA). The transistor was an essential amplifier, enabling a low-power control signal to safely and effectively manage a high-power load. The concepts of cut-off, active, and saturation regions were all observed and verified through our measurements.