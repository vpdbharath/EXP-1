## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| BHARATH D|  | 26018983 |  |
|---|---|---|---|
| 21.11.2026 | | 26ODJ102 | |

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
<img width="956" height="1099" alt="image" src="https://github.com/user-attachments/assets/5dcca685-9d22-42e6-ab33-b8a4d49be370" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1112" height="1034" alt="image" src="https://github.com/user-attachments/assets/83fbef18-a45d-4fd0-9fa6-02b1904011c5" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="863" height="594" alt="image" src="https://github.com/user-attachments/assets/75e72701-1efb-4607-80bc-5114c57379a8" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="856" height="376" alt="image" src="https://github.com/user-attachments/assets/6f21222a-7e96-4c2f-aae7-8d8ad3537b11" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="974" height="481" alt="image" src="https://github.com/user-attachments/assets/ac18dd81-4925-407b-8d3c-c857b9b86b5a" />


### B. KCL – Current measurements
<img width="1066" height="467" alt="image" src="https://github.com/user-attachments/assets/e7a12175-b086-42ff-9f7f-2d7d4282c992" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1065" height="820" alt="image" src="https://github.com/user-attachments/assets/d4cd3acb-7ab1-4fed-92c7-3795a4fe2498" />

<img width="1018" height="790" alt="image" src="https://github.com/user-attachments/assets/95977034-e135-4977-a947-133627e00c55" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1099" height="847" alt="image" src="https://github.com/user-attachments/assets/b21d09dc-b75e-4a2c-b3cd-89f90a853c39" />

<img width="1017" height="1296" alt="image" src="https://github.com/user-attachments/assets/c7e9185c-146a-4c27-8faa-2847557bf9f9" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
