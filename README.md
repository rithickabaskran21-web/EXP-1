## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |RITHICKA B  | **Reg. No.:** |26015841  |
|---|---|---|---|
| **Date:** |05/12/26 | **Batch / Section:** |260DJ084 |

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

<img width="1200" height="1600" alt="ciruit diagram exp 1" src="https://github.com/user-attachments/assets/4280fa7b-c2ed-40dd-a999-4725d5a40e7c" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1200" height="1600" alt="exp 1 beee" src="https://github.com/user-attachments/assets/045c9c13-d86a-4e42-83c3-5b5df7594bd6" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="853" height="517" alt="Screenshot 2026-12-05 154253" src="https://github.com/user-attachments/assets/ce51a8ce-63be-486e-b205-37c786af852f" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="986" height="501" alt="Screenshot 2026-12-05 155238" src="https://github.com/user-attachments/assets/72640325-4cef-4c26-8964-64dde5537689" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1200" height="1600" alt="table exp 1 kvl" src="https://github.com/user-attachments/assets/432784ff-10fd-4261-8805-bf1483bf2ef7" />


### B. KCL – Current measurements
<img width="1200" height="1600" alt="kcl exp 1 beee" src="https://github.com/user-attachments/assets/6b5be950-2b04-4caa-98bc-d855f1cb9496" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1200" height="1600" alt="kvl theory" src="https://github.com/user-attachments/assets/7ff7cc3a-8632-497d-8560-7dfc77757b0f" />
<img width="1200" height="1600" alt="kvl" src="https://github.com/user-attachments/assets/5f804b53-d2de-48d4-92c2-6c1015c7ffcf" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1200" height="1600" alt="beeeexp1" src="https://github.com/user-attachments/assets/aab3e646-fee8-4692-b9cd-5dfacd8d0667" />
<img width="1200" height="1600" alt="beee 1" src="https://github.com/user-attachments/assets/3d4761d7-7130-4730-86db-d64f088c0dee" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
