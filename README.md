## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:Harini |  | **Reg. No.:26018082 |  |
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
<img width="1423" height="737" alt="WhatsApp Image 2026-12-02 at 8 33 08 PM" src="https://github.com/user-attachments/assets/98b3f159-5b9e-4586-9c1b-20544279d456" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1571" height="800" alt="WhatsApp Image 2026-12-02 at 8 37 34 PM" src="https://github.com/user-attachments/assets/4366ca98-42bc-4501-8a0a-b8fbcb61331c" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="990" height="532" alt="image" src="https://github.com/user-attachments/assets/9f69d1fb-7d99-466a-b59a-91f3c2a8cfc8" />
<img width="437" height="662" alt="image" src="https://github.com/user-attachments/assets/d194730f-cf9e-49c0-8a24-91d33ecd0152" />
<img width="431" height="292" alt="image" src="https://github.com/user-attachments/assets/d75baa39-1d6e-4447-a656-2aad78e8d434" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="417" height="572" alt="image" src="https://github.com/user-attachments/assets/f1f4d77b-9e89-410c-ad04-2aafa33e6e3e" />
<img width="606" height="305" alt="image" src="https://github.com/user-attachments/assets/66a959c5-a892-4190-a618-371be83ab60e" />
<img width="400" height="535" alt="image" src="https://github.com/user-attachments/assets/03e1e1e3-c7ea-4f53-9267-f361b8dc5ef4" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="371" height="806" alt="image" src="https://github.com/user-attachments/assets/59ad7af2-15ae-440b-b4c2-e8a6d3dfa5a5" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="360" height="581" alt="image" src="https://github.com/user-attachments/assets/e80ab35d-28be-40b3-8f6b-45196e2f4e5c" />
<img width="320" height="137" alt="image" src="https://github.com/user-attachments/assets/be77686e-5107-44c1-9764-7369b0a4b87b" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
