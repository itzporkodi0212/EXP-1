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

<img width="732" height="666" alt="WhatsApp Image 2026-12-05 at 11 10 14 PM (1)" src="https://github.com/user-attachments/assets/ddef790f-d7ae-4ec8-9c3c-393b9be4a0f8" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="708" height="712" alt="WhatsApp Image 2026-12-05 at 11 10 14 PM" src="https://github.com/user-attachments/assets/e401e200-6053-4ed3-a9a0-db93a443cc1d" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="918" height="618" alt="Screenshot 2026-12-05 231517" src="https://github.com/user-attachments/assets/ae2093ad-6e19-42e5-aecf-17d05c6433a4" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="907" height="383" alt="Screenshot 2026-12-05 231532" src="https://github.com/user-attachments/assets/3241dfe6-9e01-49ec-85fc-7f57a2189338" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="722" height="330" alt="WhatsApp Image 2026-12-05 at 11 10 13 PM (1)" src="https://github.com/user-attachments/assets/6ef24398-9201-4797-9b93-a7480700353e" />


### B. KCL – Current measurements


<img width="722" height="330" alt="WhatsApp Image 2026-12-05 at 11 10 13 PM (1)" src="https://github.com/user-attachments/assets/0eb030aa-6216-4b27-9fd4-5768478077af" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="442" height="360" alt="Screenshot 2026-12-05 232229" src="https://github.com/user-attachments/assets/564f0c7f-daac-4148-92fb-55255b31b739" />

<img width="513" height="150" alt="Screenshot 2026-12-05 232259" src="https://github.com/user-attachments/assets/85806a6f-5176-4454-9a83-9a667932e16c" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="575" height="590" alt="Screenshot 2026-12-05 232420" src="https://github.com/user-attachments/assets/68192bb2-a85a-4128-8e53-167f4c433af9" />


<img width="550" height="517" alt="Screenshot 2026-12-05 232434" src="https://github.com/user-attachments/assets/e7cb190f-f5aa-4ea3-afe2-9e240bec750f" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
