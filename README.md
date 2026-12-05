## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:* RITHICKA B* |  | **Reg. No.:*26015841* |  |
|---|---|---|---|
| **Date:** | 05/12/2026| **Batch / Section:* 260DJ084* | |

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

<img width="1200" height="1600" alt="ciruit diagram exp 1" src="https://github.com/user-attachments/assets/e0dc5ec5-7994-4d89-b500-b4b18b8377d1" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1200" height="1600" alt="exp 1 beee" src="https://github.com/user-attachments/assets/e0ea50db-c7c0-4af5-aae3-106d97240bd8" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="853" height="517" alt="Screenshot 2026-12-05 154253" src="https://github.com/user-attachments/assets/19e89443-e5d8-45d2-add5-441f1645a53f" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="986" height="501" alt="Screenshot 2026-12-05 155238" src="https://github.com/user-attachments/assets/51f2f8cb-dfc8-4a82-af7a-5b14e9ec5c6a" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1200" height="1600" alt="table exp 1 kvl" src="https://github.com/user-attachments/assets/110cbc29-df60-453c-9f2c-ff50dc4533bc" />


### B. KCL – Current measurements

<img width="1200" height="1600" alt="kcl exp 1 beee" src="https://github.com/user-attachments/assets/799ec03f-19cd-46e4-86f7-5bc720a015ae" />


## CALCULATIONS



According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

*<img width="1200" height="1600" alt="kvl theory" src="https://github.com/user-attachments/assets/650b8d43-c1be-4025-bffa-a01eaa23dc39" />
<img width="1200" height="1600" alt="kvl" src="https://github.com/user-attachments/assets/3423d635-3db7-400a-a45c-89a502b95715" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1200" height="1600" alt="beeeexp1" src="https://github.com/user-attachments/assets/924e7626-57d6-4228-866b-300385f32338" />
<img width="1200" height="1600" alt="beee 1" src="https://github.com/user-attachments/assets/7d4a25df-3337-43e8-939d-f2b8b2d05dd9" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
