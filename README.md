## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:*E Porkodi* |  | **Reg. No.:*26010232* |  |
|---|---|---|---|
| **Date:*04/12/2026* | | **Batch / Section:*260DJ102* | |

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

<img width="732" height="666" alt="WhatsApp Image 2026-12-05 at 11 10 14 PM (1)" src="https://github.com/user-attachments/assets/6a469ff0-348c-4c06-bea9-59569822c1e8" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="708" height="712" alt="WhatsApp Image 2026-12-05 at 11 10 14 PM" src="https://github.com/user-attachments/assets/60439fb9-76b1-41d7-acde-538d48ceb7ba" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="918" height="618" alt="Screenshot 2026-12-05 231517" src="https://github.com/user-attachments/assets/6c92f37f-5fcd-4c57-a47b-ff445bf277de" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="907" height="383" alt="Screenshot 2026-12-05 231532" src="https://github.com/user-attachments/assets/5cd3ed26-c715-48eb-9697-5fdb82cf6c72" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="722" height="330" alt="WhatsApp Image 2026-12-05 at 11 10 13 PM (1)" src="https://github.com/user-attachments/assets/d6ee27b5-0824-49dd-82f9-70ce279023fa" />




### B. KCL – Current measurements

<img width="706" height="334" alt="WhatsApp Image 2026-12-05 at 11 10 13 PM" src="https://github.com/user-attachments/assets/e7146d90-44a1-4bea-93fe-e408ef112982" />



## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="442" height="360" alt="Screenshot 2026-12-05 232229" src="https://github.com/user-attachments/assets/980db2fa-b1bd-4b4b-bdf4-c750d1968c5a" />
<img width="513" height="150" alt="Screenshot 2026-12-05 232259" src="https://github.com/user-attachments/assets/0c621e6f-55f1-45b9-bb22-11f9b5eba7bf" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="575" height="590" alt="Screenshot 2026-12-05 232420" src="https://github.com/user-attachments/assets/6f06e0f9-3bf8-4248-8d5e-080fe029e7a4" />
<img width="550" height="517" alt="Screenshot 2026-12-05 232434" src="https://github.com/user-attachments/assets/43a1a493-5744-4eed-b6b8-6a0d238cf82f" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
