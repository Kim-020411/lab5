# Experiment 5

## Implementation of Addressing Modes using Logisim

---

## Objective

The objective of this experiment is to design and implement different addressing modes using digital circuits in Logisim Evolution. The aim is to understand how data is accessed, manipulated, and transferred using various addressing techniques in digital systems.

---

## Background Study

Addressing modes define the way in which operands are accessed by an instruction. They determine how the data required for an operation is obtained.

Common addressing modes include operations such as shifting and rotating data. These operations are essential in digital systems for bit manipulation, arithmetic operations, and data movement.

In this experiment, different addressing modes such as logical shifts, arithmetic shifts, and rotate operations are implemented using combinational logic and multiplexers.

---

## Experiment Description

In this experiment, multiple addressing mode operations were implemented using logic gates and multiplexers.

The input data was first stored in a register. Various operations such as:

- Arithmetic Shift Left (ASL)  
- Logical Shift Right (LSR)  
- Logical Shift Left (LSL)  
- Arithmetic Shift Right (ASR)  
- Rotate Right (RR)  
- Rotate Left (RL)  
- Rotate Right with Carry (RRC)  
- Rotate Left with Carry (RLC)  

were designed using combinational logic circuits.

Each operation was implemented separately and connected to a multiplexer. The multiplexer selects the desired addressing mode based on control signals.

The output of the selected operation was then displayed and verified.

---

## Circuit Diagram

(Uploaded along with the file)

---

## Observations

1. All addressing modes performed correct bit manipulation based on the selected control input.  
2. The multiplexer successfully selected the required operation among multiple addressing modes.  
3. Shift operations correctly moved bits left or right while introducing appropriate values.  
4. Rotate operations correctly cycled bits within the register.  
5. Carry-based rotations (RRC, RLC) correctly handled the carry bit during rotation.  
6. The output matched expected results for all tested input combinations.  

---

## Result

All addressing modes were successfully implemented using combinational logic and multiplexers in Logisim. The circuit correctly performed shift and rotate operations based on the selected control signals.

---

## Conclusion

This experiment helped in understanding different addressing modes and their implementation in digital systems. It demonstrated how various bit manipulation techniques such as shifting and rotation can be implemented using logic circuits. It also highlighted the importance of multiplexers in selecting operations and controlling data flow in digital design.
