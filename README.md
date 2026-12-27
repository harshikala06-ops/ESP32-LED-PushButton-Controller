# ESP32-LED-PushButton-Controller
Beginner Embedded Systems project using ESP32 GPIO and push button interfacing.


# ESP32 PUSH BUTTON CONTROLLED LED

## 1. Abstract

This project demonstrates the interfacing of a push button and an LED with an ESP32 microcontroller using the Wokwi simulation platform. The push button is used as a digital input, while the LED acts as a digital output. The ESP32 reads the button state and controls the LED accordingly. When the button is pressed, the LED turns ON, and when the button is released, the LED turns OFF. This project introduces fundamental embedded systems concepts, including GPIO configuration, digital input/output operations and microcontroller programming.

## 2. Introduction

ESP32 is a powerful microcontroller widely used in embedded systems and Internet of Things applications. It provides General Purpose Input/Output (GPIO) pins that allow it to interact with external electronic components.

In this project, an ESP32 is programmed to control an LED using a push button. The project is designed and tested virtually using Wokwi, an online electronics simulation platform.

## 3. Aim and Objectives

**Aim:**

To design and simulate a push-button-controlled LED system using the ESP32 microcontroller.

**Objectives:**

- To understand ESP32 GPIO pins.
- To interface a push button with a microcontroller.
- To control an LED using digital output.
- To understand the INPUT_PULLUP configuration.
- To develop basic embedded C programming skills.
- To verify circuit operation through Wokwi simulation.
## Testing and Results

The ESP32 Push Button Controlled LED project was successfully simulated using Wokwi.

**Test Results:**
- When the push button is pressed, the LED turns ON.
- When the push button is released, the LED turns OFF.
- The circuit responds correctly to repeated button presses.

**Result:** The project successfully demonstrates digital input and output control using ESP32 GPIO pins.



# ESP32 Push Button Controlled LED

## 1. Project Overview

The **ESP32 Push Button Controlled LED** is a beginner-level Embedded Systems project developed using the ESP32 microcontroller and the Wokwi online simulation platform.

The main purpose of this project is to control an LED using a push button connected to the ESP32 GPIO pins.

When the push button is pressed, the ESP32 detects the input signal and switches ON the LED. When the button is released, the LED switches OFF.

This project demonstrates the basic concepts of digital input/output interfacing, GPIO configuration and embedded C programming.

## 2. Project Objectives

- To understand the basic architecture and operation of the ESP32 microcontroller.
- To learn GPIO pin configuration.
- To interface a push button with the ESP32.
- To control an LED using digital output.
- To understand the INPUT_PULLUP function.
- To develop basic embedded C programming skills.
- To design and test an electronic circuit using Wokwi simulation.

## 3. Components Required

The following virtual components are used in this project:

| S.No | Component | Quantity |
|---|---|---|
| 1 | ESP32 Development Board | 1 |
| 2 | LED | 1 |
| 3 | Push Button | 1 |
| 4 | 220Ω Resistor | 1 |
| 5 | Connecting Wires | As required |

**Note:** All components are used virtually in the Wokwi simulation environment. No physical hardware is used.

## 4. Software Requirements

- Wokwi Online Simulator
- Arduino-style Embedded C/C++ programming
- Web browser
- GitHub for source code storage and project documentation

## 5. Circuit Connections

The ESP32 is connected to a push button and an LED using its GPIO pins.

| ESP32 Pin | Component | Connection |
|---|---|---|
| GPIO 2 | LED | LED through current-limiting resistor |
| GPIO 4 | Push Button | Button input |
| GND | LED | LED cathode |
| GND | Push Button | Other button terminal |

**Input Configuration:**
The GPIO 4 pin is configured as INPUT_PULLUP. The internal pull-up resistor keeps the input HIGH when the button is not pressed. When the button is pressed, the input becomes LOW.

## 6. Working Principle

The project operates based on digital input and output control.

1. The ESP32 initializes GPIO 2 as an OUTPUT pin.
2. GPIO 4 is configured as INPUT_PULLUP.
3. The microcontroller continuously reads the push-button state.
4. When the button is pressed, the input becomes LOW.
5. The ESP32 detects the LOW signal and switches ON the LED.
6. When the button is released, the input becomes HIGH.
7. The ESP32 switches OFF the LED.

This process repeats continuously in the main loop.

## 7. Source Code

```cpp
#define LED_PIN 2
#define BUTTON_PIN 4

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
}

void loop() {
  int buttonState = digitalRead(BUTTON_PIN);

  if (buttonState == LOW) {
    digitalWrite(LED_PIN, HIGH);
  }
  else {
    digitalWrite(LED_PIN, LOW);
  }
}
```

## 8. Code Explanation

**1. Pin Definition**

`#define LED_PIN 2`

Defines GPIO 2 as the LED output pin.

`#define BUTTON_PIN 4`

Defines GPIO 4 as the push-button input pin.

**2. Setup Function**

`void setup()`

Runs once when the ESP32 starts.

`pinMode(LED_PIN, OUTPUT);`

Configures GPIO 2 as an output.

`pinMode(BUTTON_PIN, INPUT_PULLUP);`

Configures GPIO 4 as an input with the internal pull-up resistor enabled.

**3. Loop Function**

`void loop()`

Runs continuously while the ESP32 is operating.

`digitalRead(BUTTON_PIN);`

Reads the current push-button state.

`if (buttonState == LOW)`

Checks whether the button is pressed.

`digitalWrite(LED_PIN, HIGH);`

Switches ON the LED.

`digitalWrite(LED_PIN, LOW);`

Switches OFF the LED.

## 9. Simulation Procedure

The project is implemented using the Wokwi online simulator.

Steps followed:

1. Open the Wokwi website.
2. Create a new ESP32 project.
3. Add an ESP32 development board.
4. Add an LED, resistor and push button.
5. Connect the components to the appropriate GPIO pins.
6. Write the Arduino-style Embedded C/C++ program.
7. Start the simulation.
8. Press the push button and observe the LED.
9. Release the button and verify that the LED turns OFF.

## 10. Testing and Results

The project was successfully tested using the Wokwi simulation platform.

| Test Case | Input Condition | Expected Output | Result |
|---|---|---|---|
| 1 | Button released | LED OFF | PASS |
| 2 | Button pressed | LED ON | PASS |
| 3 | Button released again | LED OFF | PASS |
| 4 | Repeated button pressing | LED switches ON/OFF | PASS |

**Simulation Result:**

The LED successfully turns ON when the push button is pressed and turns OFF when the push button is released.

The project demonstrates successful digital input and output interfacing using the ESP32.

Simulation
Developed and tested using Wokwi ESP32 Simulator.

Wokwi Project: https://wokwi.com/projects/484552913378913281

## 11. Applications

The basic concepts demonstrated in this project can be extended to:

- Home automation systems.
- Smart lighting control.
- Industrial control panels.
- Digital switching systems.
- IoT-based control applications.
- Embedded system learning and prototyping.

## 12. Advantages

- Simple and beginner-friendly project.
- Helps understand GPIO interfacing.
- Demonstrates real-time input and output control.
- No physical hardware is required for simulation.
- Easy to modify and expand.
- Provides practical experience with ESP32 programming.

## 13. Limitations

- The project is implemented only through simulation.
- Physical hardware performance is not evaluated.
- Only one push button and one LED are used.
- No wireless communication or IoT functionality is included.

## 14. Future Scope

This project can be extended by:

- Controlling multiple LEDs using different push buttons.
- Adding Wi-Fi-based LED control.
- Developing a mobile-based LED control system.
- Integrating sensors for automatic lighting.
- Implementing smart home automation using ESP32.

## 15. Conclusion

The ESP32 Push Button Controlled LED project was successfully designed, programmed and tested using the Wokwi online simulation platform.

Through this project, the fundamental concepts of GPIO configuration, digital input/output interfacing, push-button operation and embedded C/C++ programming were understood.

The project provided practical introductory experience in embedded systems development and established a foundation for more advanced ESP32 and IoT-based applications.

## 16. Project Links

- **GitHub Repository:** Add your GitHub repository URL here.
- **Wokwi Simulation:** Add your Wokwi project URL here.

## 17. Skills Learned

- ESP32 Microcontroller Basics
- GPIO Programming
- Digital Input and Output Interfacing
- Push Button Interfacing
- LED Control
- Embedded C/C++ Programming
- Wokwi Circuit Simulation
- GitHub Repository Management

---

**Project Domain:** Embedded Systems

**Microcontroller:** ESP32

**Programming Language:** Arduino C/C++

**Simulation Platform:** Wokwi

**Implementation Type:** Simulation-Based Project

**Project Level:** Beginner
