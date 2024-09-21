Choosing a Timer:

The ATmega328P has three timers: Timer0, Timer1, and Timer2.
* Timer0: 8-bit timer; controls PB3 (OC0A) and PB4 (OC0B). You can call them with the Timer/Counter Control Register for A and B (TCCR0A & TCCR0B)  
* Timer1: 16-bit timer; provides more precision but is not necessary for simple LED dimming.
* Timer2: Another 8-bit timer, similar to Timer0.

For simplicity, Timer0 is a good choice for PWM because it’s widely used in Arduino projects.

# Code example

void setup_timer0() {

    // Timer0 is chosen; we will configure it in the following steps.

}