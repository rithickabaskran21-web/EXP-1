## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |RITHICKA B  | **Reg. No.:** |26015841|
|---|---|---|---|
| **Date:** |5/12/2026 | **Batch / Section:** |26ODJ084 |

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

<img width="1200" height="1600" alt="ciruit diagram exp 1" src="https://github.com/user-attachments/assets/6495abc3-92b4-4320-baff-bbd50b840c80" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1200" height="1600" alt="exp 1 beee" src="https://github.com/user-attachments/assets/4ee37462-a5b9-4c39-89f1-629b762c6635" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="853" height="517" alt="Screenshot 2026-12-05 154253" src="https://github.com/user-attachments/assets/33d88e41-757d-4c51-be8a-0a101bb97098" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="986" height="501" alt="Screenshot 2026-12-05 155238" src="https://github.com/user-attachments/assets/b2e9812f-6a47-4e50-8e51-df7cb7cdda75" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1200" height="1600" alt="table exp 1 kvl" src="https://github.com/user-attachments/assets/e038f56b-7811-4120-9872-4933ce419a5f" />



### B. KCL – Current measurements

<img width="1200" height="1600" alt="kcl exp 1 beee" src="https://github.com/user-attachments/assets/9cf8c925-27c9-48b8-8d81-a3398b54868a" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1200" height="1600" alt="kvl theory" src="https://github.com/user-attachments/assets/96d62133-5bcb-4490-b2b6-fb1070c10aa4" />
<img width="1200" height="1600" alt="kvl" src="https://github.com/user-attachments/assets/8ea844bd-6d11-4cda-bb96-17902e18b10d" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1200" height="1600" alt="beeeexp1" src="https://github.com/user-attachments/assets/ffef4d2a-8271-40d2-bd0c-21f27629f6d8" />
<img width="1200" height="1600" alt="beee 1" src="https://github.com/user-attachments/assets/1f0b381d-2e85-4255-b3db-55cc66a1a308" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
