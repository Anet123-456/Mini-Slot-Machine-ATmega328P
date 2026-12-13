# 🎰 Mini Slot Machine Using ATmega328P

An embedded systems microproject that simulates a simple electronic slot machine using an ATmega328P microcontroller, LEDs, push buttons, and a buzzer. The system allows users to stop three independently running LED reels and checks whether all three selected positions match to determine the winning condition.

## 📌 Project Overview

The Mini Slot Machine is an interactive electronic game developed using the ATmega328P microcontroller and Embedded C programming.

The system consists of three LED-based reels, each containing three LEDs representing different positions. The LEDs blink sequentially to simulate spinning reels. Users can stop each reel individually using dedicated push buttons.

Once all three reels are stopped, the microcontroller compares their final positions. If all three positions match, the buzzer produces an alert indicating a win.

## ⚙️ How It Works

1. When the circuit is powered ON, the buzzer is activated briefly as an initial test.
2. The LEDs in the first reel start blinking sequentially, simulating rotation.
3. The user presses the corresponding push button to stop the first reel.
4. The same process continues for the second and third reels.
5. After all three reels stop, the ATmega328P compares their selected positions.
6. If all three positions match, the buzzer activates for one second to indicate a winning combination.
7. After a short delay, the LEDs are cleared, the reel positions are reset, and the game restarts automatically.

## 🧰 Hardware Components

| Component | Quantity |
|---|---:|
| ATmega328P Microcontroller | 1 |
| LEDs | 9 |
| Push Buttons | 3 |
| 10kΩ Resistors | 3 |
| 330Ω Current-Limiting Resistors | 9 |
| Active Buzzer | 1 |
| 16 MHz Crystal Oscillator | 1 |
| 22pF Ceramic Capacitors | 2 |
| Connecting Wires | As required |
| 5V Regulated Power Supply | 1 |

## 🔌 Circuit Design

The circuit was designed and simulated using Proteus before hardware implementation.

The ATmega328P acts as the main controller, interfacing with the LED indicators, push buttons, and buzzer.

### Main Connections

- **LEDs:** Nine LEDs are arranged into three groups, representing the three reels.
- **Push Buttons:** Three buttons are used to stop the corresponding reels independently.
- **Buzzer:** Provides an audible indication when the winning condition is satisfied.
- **Crystal Oscillator:** A 16 MHz crystal provides the external clock.
- **Power Supply:** A regulated 5V supply powers the circuit.

## 💻 Software Implementation

**Programming Language:** Embedded C  
**Microcontroller:** ATmega328P  
**Development Environment:** AVR-GCC  
**Simulation Software:** Proteus

The program uses AVR registers for direct hardware control.

### Important Programming Concepts

- Digital input and output configuration using DDR registers.
- LED control using PORT registers.
- Push-button input detection using PIN registers.
- Sequential LED operation using delay functions.
- Conditional statements for checking the winning combination.
- Automatic game reset using an infinite loop.

### Winning Logic

The microcontroller checks whether the three reel positions are equal.

`reel1 == reel2 && reel2 == reel3`

If the condition is TRUE, the buzzer is activated to indicate a win.

## 🛠️ Hardware Implementation

The circuit was assembled on a general-purpose PCB using the ATmega328P, nine LEDs, three push buttons, resistors, a crystal oscillator, and an active buzzer.

The completed hardware demonstrates the interaction between the microcontroller, input devices, and output indicators.

## 🎯 Project Objectives

- To understand ATmega328P microcontroller interfacing.
- To implement digital input and output operations.
- To develop interactive game logic using Embedded C.
- To understand push-button interfacing and LED control.
- To implement conditional decision-making using a microcontroller.
- To integrate hardware components into a functional embedded system.

## 📚 Learning Outcomes

Through this project, we gained practical experience in:

- AVR microcontroller programming.
- Embedded C programming.
- Digital I/O interfacing.
- Hardware assembly and circuit testing.
- Proteus circuit simulation.
- Implementing real-time interactive logic.

## 🏁 Conclusion

The Mini Slot Machine successfully demonstrates the use of an ATmega328P microcontroller to develop a simple interactive electronic game. By integrating LED-based reels, push-button controls, and a buzzer, the project demonstrates the practical application of embedded C programming, digital interfacing, and conditional logic in embedded systems.


Department of Electronics and Communication Engineering  
Mar Athanasius College of Engineering (Autonomous), Kothamangalam

Academic Year: 2026–2027

---

*Embedded System Microproject | S5 LB | Group 21*
