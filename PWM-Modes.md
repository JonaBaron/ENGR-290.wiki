There are different PWM modes, with Fast PWM and Phase Correct PWM being the most common.
    
* Fast PWM : The timer counts from 0 to 255 (in 8-bit mode), then resets to 0. This mode generates a PWM signal quickly and is efficient for controlling brightness.
* Phase Correct PWM : The timer counts up and down, which can result in smoother transitions but operates at a lower frequency.

To configure the timer for Fast PWM, specific bits in the Timer Control Register (TCCR0A) are set. For example, WGM00 and WGM01 are set to configure Fast PWM.

# Code example
void setup_timer0() {

    // Set Timer0 to Fast PWM mode

    TCCR0A |= (1 << WGM00) | (1 << WGM01);   // Fast PWM mode

}