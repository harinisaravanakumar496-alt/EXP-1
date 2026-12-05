## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:**|  Harini S| **Reg. No.:**| 26018082|
|---|---|---|---|
| **Date:** |26/11/2026 | **Batch / Section:** |26ODJ102 |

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
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/69a8ffe6-8824-4f2f-9896-634c1371bfc4" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/112ed294-4ab9-4ba7-bfa4-a70ec9f68250" />




**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1346" height="632" alt="image" src="https://github.com/user-attachments/assets/fd277e84-7b77-4378-a02a-1b691fa83cc9" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1279" height="654" alt="image" src="https://github.com/user-attachments/assets/5184cdfd-38f7-44f7-8f0c-f90c6446d108" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100|  16.68| 27.8|55.6 | 100.05|
| Practical | 100| 16.7| 27.8| 55.6| 100.1|

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | -1.48| 1.85| 0.56| |52.63 |
| Practical | | 1.58| 1.05| 0.53| | 52.6|

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1435" height="1080" alt="image" src="https://github.com/user-attachments/assets/01a69a9b-fa04-421e-a4ba-be2db529dfc3" />

<img width="1562" height="598" alt="image" src="https://github.com/user-attachments/assets/5da9d6ad-7a24-4487-93ed-926378e87804" />




**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1431" height="1080" alt="image" src="https://github.com/user-attachments/assets/4085d0f0-78ca-43f2-b490-bf143b48ef49" />
<img width="1487" height="1080" alt="image" src="https://github.com/user-attachments/assets/3994ee11-c81c-44f5-b55f-8beb75fda033" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
