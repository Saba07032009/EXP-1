## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: Sabarathinam S |  | **Reg. No.:26018193 |  |
|---|---|---|---|
| **Date: 17-11-2026 | | **Batch / Section: B.E Cse | |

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

<img width="1600" height="641" alt="WhatsApp Image 2026-12-01 at 6 16 30 PM" src="https://github.com/user-attachments/assets/56728283-d5b7-44a5-a3e9-ced7aca000f9" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="590" alt="WhatsApp Image 2026-12-01 at 6 16 30 PM" src="https://github.com/user-attachments/assets/7e628e14-8f8e-4b51-841b-5c1ce5676df8" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="885" height="620" alt="Screenshot 2026-09-30 162000" src="https://github.com/user-attachments/assets/6e00b668-ac30-419e-9f34-6ab0109d9abe" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="808" height="562" alt="Screenshot 2026-10-07 154244" src="https://github.com/user-attachments/assets/ecf21795-5183-47f8-a907-01de13cf1db0" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1600" height="565" alt="WhatsApp Image 2026-12-01 at 6 16 31 PM" src="https://github.com/user-attachments/assets/4a2228be-ebd9-4ee5-97e9-3cad55a9524d" />

### B. KCL – Current measurements

<img width="1600" height="593" alt="WhatsApp Image 2026-12-01 at 6 16 31 PM (1)" src="https://github.com/user-attachments/assets/543e4488-b645-4bcf-8a44-04e5cc22c02c" />



## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1449" alt="WhatsApp Image 2026-12-01 at 6 16 32 PM" src="https://github.com/user-attachments/assets/0cbfd6f0-af7a-473c-8bd7-2ce3c432814c" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-01 at 6 10 21 PM" src="https://github.com/user-attachments/assets/c24309ae-807c-41ae-b9e6-ad8f122be4da" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
