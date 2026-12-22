# 4-bit Binary Adder/Subtractor

## 1. Introduction
A 4-bit binary adder/subtractor is a digital electronic circuit that performs both binary addition and subtraction using two 4-bit binary numbers. The operation is selected using a mode control switch.

## 2. Objective
To design and simulate a 4-bit binary adder/subtractor circuit using logic ICs, switches and LED indicators to perform binary arithmetic operations.

## 3. Components Required
- 74HC83 – 4-bit Binary Adder IC
- 74HC86 – XOR Gate IC
- Toggle switches
- LEDs
- 220Ω resistors
- Breadboard
- Jumper wires
- 5V DC power supply
  
## Complete circuit diagram
<img width="1528" height="635" alt="4 Bit ADDER SUBTRACTOR" src="https://github.com/user-attachments/assets/cf6a3001-bc31-4fbb-8444-86fbe3a94ce8" />

## 4. Working Principle

The circuit uses a 74HC83 adder IC and 74HC86 XOR gate IC.

- Two 4-bit binary numbers A and B are provided through toggle switches.
- When the mode switch (M) is 0, the circuit performs addition (A + B). The B inputs remain unchanged and the carry input is 0.
- When the mode switch (M) is 1, the XOR gates invert the B inputs and the carry input becomes 1.
- Subtraction is performed using the 2's complement method.
- The output LEDs display the resulting binary sum or difference.

## 5. Mode Selection

| Mode (M) | Operation | Carry Input |
|---|---|---|
| 0 | Addition (A + B) | 0 |
| 1 | Subtraction (A - B) | 1 |

## 6. Example Operations
example 1:

<img width="526" height="356" alt="image" src="https://github.com/user-attachments/assets/c5afc60f-f0df-427c-a59c-223c6326d1fa" />
example2:

<img width="667" height="376" alt="image" src="https://github.com/user-attachments/assets/27e536fc-cb65-4daa-87ce-ed7b05057bb9" />

## 7. Truth Table
<img width="622" height="412" alt="image" src="https://github.com/user-attachments/assets/5e628424-6604-4aa4-9b4b-c20967095b6b" />

## 8. Applications
- Digital calculators
- Arithmetic Logic Units (ALU)
- Digital computers
- Microprocessor-based systems
- Digital signal processing circuits

## 9. Conclusion

The 4-bit binary adder/subtractor circuit successfully performs both addition and subtraction using a single adder IC and XOR gates. The mode selection switch determines the operation, and the output LEDs display the binary result.

## 10. Simulation

The circuit was designed and simulated using a digital circuit simulation platform. The input switches allow selection of binary numbers and operation mode, while LEDs indicate the output.

tinkercad link:https://www.tinkercad.com/things/2lX8z5FS7n1/editel?sharecode=1sCuTAYXUP6fabw4TrpkVz3xBJhUhTfZSmoUqWxUS3U
