## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | PRAGADEESH M| **Reg. No.:** |212225040309 |
|---|---|---|---|
| **Date:** |13/10/26 | **Batch / Section:** | 26OD2248|


---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="567" height="387" alt="image" src="https://github.com/user-attachments/assets/fadda2d9-8259-4c6e-993f-88d4ff24876b" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="407" height="357" alt="image" src="https://github.com/user-attachments/assets/c1e727b4-c8e0-4884-915f-44bc3cf6411f" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="511" height="300" alt="image" src="https://github.com/user-attachments/assets/d4ee8b7b-8f20-4f19-b2ef-e5645499e9b4" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="517" height="342" alt="image" src="https://github.com/user-attachments/assets/1cf6cf80-92a8-4e35-a09b-b140c0062c42" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="647" height="283" alt="image" src="https://github.com/user-attachments/assets/7c62c494-3e62-4ca4-bab6-0feca8c09aa7" />


### B. KCL – Current measurements

<img width="372" height="226" alt="image" src="https://github.com/user-attachments/assets/2183bca2-1f1e-4fc5-860d-31287fa411dc" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="358" height="237" alt="image" src="https://github.com/user-attachments/assets/218db715-e9ca-4d62-9e0d-6a4cb0edf51c" />
<img width="375" height="292" alt="image" src="https://github.com/user-attachments/assets/f2c72364-e6de-4ed0-8d45-7d879baccf73" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="593" height="483" alt="image" src="https://github.com/user-attachments/assets/5c4862f4-e0a1-4f37-b0eb-729cdf8dc1f8" />
<img width="653" height="241" alt="image" src="https://github.com/user-attachments/assets/686e09b5-fc04-4d27-9282-697f3779f2cf" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
