Here's your content formatted for a GitHub wiki page:

# Microcontroller Pin Configuration

## 1. PORTB

**Total Pins:** 8 (PB0 to PB7)

### Pin Configuration and Functions:

| Pin  | Arduino Pin       | Primary Functions                                   |
|------|-------------------|-----------------------------------------------------|
| PB0  | Digital 8         | - Digital I/O<br>- OC0A (Timer/Counter0 Output Compare A) |
| PB1  | Digital 9         | - Digital I/O<br>- OC1A (Timer/Counter1 Output Compare A)<br>- PWM |
| PB2  | Digital 10        | - Digital I/O<br>- SS (SPI Slave Select)           |
| PB3  | Digital 11        | - Digital I/O<br>- MOSI (SPI Master Out Slave In)  |
| PB4  | Digital 12        | - Digital I/O<br>- MISO (SPI Master In Slave Out)  |
| PB5  | Digital 13        | - Digital I/O<br>- SCK (SPI Serial Clock)<br>- PWM  |
| PB6  | Not Available (XTAL1) | - XTAL1 (Crystal Oscillator Input)<br>- Digital I/O (if crystal not used) |
| PB7  | Not Available (XTAL2) | - XTAL2 (Crystal Oscillator Output)<br>- Digital I/O (if crystal not used) |

### Key Features:

- **SPI Communication:** PB2 (SS), PB3 (MOSI), PB4 (MISO), and PB5 (SCK) are dedicated to the Serial Peripheral Interface (SPI) protocol, enabling high-speed synchronous data transfer with peripheral devices.
- **PWM Outputs:** PB0, PB1, and PB5 can generate PWM signals, useful for controlling motors, LEDs, and other actuators.
- **External Crystal Oscillator:** PB6 and PB7 are typically used for connecting an external crystal oscillator to provide accurate timing. If not used for this purpose, they can function as general digital I/O pins.

---

## 2. PORTC

**Total Pins:** 7 (PC0 to PC6)

### Pin Configuration and Functions:

| Pin  | Arduino Pin       | Primary Functions                                   |
|------|-------------------|-----------------------------------------------------|
| PC0  | Analog 0 (A0)     | - ADC0 (Analog-to-Digital Converter Channel 0)<br>- Digital I/O |
| PC1  | Analog 1 (A1)     | - ADC1 (ADC Channel 1)<br>- Digital I/O           |
| PC2  | Analog 2 (A2)     | - ADC2 (ADC Channel 2)<br>- Digital I/O           |
| PC3  | Analog 3 (A3)     | - ADC3 (ADC Channel 3)<br>- Digital I/O           |
| PC4  | Analog 4 (A4) / SDA | - ADC4 (ADC Channel 4)<br>- SDA (I²C Data Line)   |
| PC5  | Analog 5 (A5) / SCL | - ADC5 (ADC Channel 5)<br>- SCL (I²C Clock Line)  |
| PC6  | RESET             | - RESET (Microcontroller Reset Pin)                |

### Key Features:

- **Analog Inputs:** PC0 to PC5 serve as analog input channels (ADC0 to ADC5), allowing the microcontroller to read varying voltage levels from sensors and other analog devices.
- **I²C Communication:** PC4 (SDA) and PC5 (SCL) are dedicated to the Inter-Integrated Circuit (I²C) protocol, facilitating communication with multiple peripheral devices using just two wires.
- **Reset Functionality:** PC6 is hardwired as the RESET pin, enabling the microcontroller to be reset externally. This pin should generally not be used for other purposes to avoid unintended resets.

---

## 3. PORTD

**Total Pins:** 8 (PD0 to PD7)

### Pin Configuration and Functions:

| Pin  | Arduino Pin       | Primary Functions                                   |
|------|-------------------|-----------------------------------------------------|
| PD0  | Digital 0 (RX)    | - RXD (USART Receive)<br>- Digital I/O             |
| PD1  | Digital 1 (TX)    | - TXD (USART Transmit)<br>- Digital I/O            |
| PD2  | Digital 2         | - INT0 (External Interrupt 0)<br>- Digital I/O     |
| PD3  | Digital 3         | - INT1 (External Interrupt 1)<br>- OC2B (Timer/Counter2 Output Compare B)<br>- PWM |
| PD4  | Digital 4         | - T0 (Timer/Counter0 External Clock Input)<br>- Digital I/O |
| PD5  | Digital 5         | - OC0B (Timer/Counter0 Output Compare B)<br>- PWM<br>- Digital I/O |
| PD6  | Digital 6         | - OC0A (Timer/Counter0 Output Compare A)<br>- PWM<br>- Digital I/O |
| PD7  | Digital 7         | - Digital I/O                                       |

### Key Features:

- **UART Communication:** PD0 (RXD) and PD1 (TXD) are designated for Universal Synchronous/Asynchronous Receiver/Transmitter (USART) communication, enabling serial data exchange with computers and other serial devices.
- **External Interrupts:** PD2 (INT0) and PD3 (INT1) can be configured to trigger interrupts based on external events, allowing the microcontroller to respond promptly to changes like button presses or sensor signals.
- **PWM Outputs:** PD3, PD5, and PD6 can generate PWM signals using Timer/Counter0 and Timer/Counter2, useful for applications requiring variable power control.
- **Timer/Counters:** PD4 serves as an external clock input for Timer/Counter0, enabling the counting of external events or synchronization with external timing signals.

---

## Additional Considerations

- **Shared Functions:** Some pins have multiple functionalities. For example, pins used for SPI (on PORTB) can also serve as general-purpose I/O pins when SPI communication is not in use.
- **Pin Conflicts:** When using certain communication protocols (like SPI or I²C), ensure that the corresponding pins are not being used simultaneously for conflicting purposes.
- **Analog vs. Digital:** While PORTC pins PC0 to PC5 can function as both analog and digital inputs, switching between these modes requires proper configuration in the microcontroller's registers.
- **Default States:** Upon reset, certain pins may have default states or configurations (e.g., pull-up resistors enabled). It's essential to configure each pin according to the specific needs of your application.

---

## Pin Mapping Reference

For a quick reference, here's how the ATmega328P ports correspond to the Arduino Uno's digital and analog pins:

- **Digital Pins:**
  - **PORTB:** Arduino Digital Pins 8 to 13
  - **PORTD:** Arduino Digital Pins 0 to 7

- **Analog Pins:**
  - **PORTC:** Arduino Analog Pins A0 to A5

> **Note:** Some Arduino functions (like Serial, SPI, and I2C) are tied to specific PORTB, PORTC, and PORTD pins. Ensure you consult the Arduino documentation when using these protocols to avoid conflicts.
