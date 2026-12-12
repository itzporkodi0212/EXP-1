## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |E Porkodi  | **Reg. No.:** |26010232  |
|---|---|---|---|
| **Date:** |04/12/2026 | **Batch / Section:** |CSE |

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

<img width="1600" height="734" alt="WhatsApp Image 2026-12-12 at 8 29 08 AM" src="https://github.com/user-attachments/assets/c6cd3277-d336-43e4-acaf-b7cb3d3d12e9" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="734" alt="WhatsApp Image 2026-12-12 at 8 29 09 AM" src="https://github.com/user-attachments/assets/ed0abb50-e72c-4634-8ae8-8776e74e6b22" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="757" height="508" alt="Screenshot 2026-12-12 090307" src="https://github.com/user-attachments/assets/37a21faf-9c27-4eab-8de1-40fb6f088394" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="745" height="310" alt="Screenshot 2026-12-12 090320" src="https://github.com/user-attachments/assets/f86ce33e-bc1c-4b9b-a346-eeb4efeaa1b6" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1599" height="899" alt="WhatsApp Image 2026-12-12 at 8 31 00 AM" src="https://github.com/user-attachments/assets/239fab8f-f3bb-41e6-848a-cd1e528abc97" />

### B. KCL – Current measurements

<img width="1599" height="820" alt="WhatsApp Image 2026-12-12 at 8 31 53 AM" src="https://github.com/user-attachments/assets/52d1ff79-2e42-4463-85fd-2f5ed1e60ad8" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="734" height="1600" alt="WhatsApp Image 2026-12-12 at 8 59 41 AM" src="https://github.com/user-attachments/assets/45033a2c-3283-4173-91d3-b3a8d88bd369" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="734" height="1600" alt="WhatsApp Image 2026-12-12 at 8 59 41 AM (1)" src="https://github.com/user-attachments/assets/37291b8a-ad96-4c7f-845e-750bde63d4d7" />
<img width="734" height="1600" alt="WhatsApp Image 2026-12-12 at 8 59 42 AM" src="https://github.com/user-attachments/assets/b05ce53d-0969-4e3d-9047-4eab5bf82d61" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
